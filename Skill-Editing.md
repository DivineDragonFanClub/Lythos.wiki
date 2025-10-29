# Skill.xml
Please read everything.
<details>
<summary>Click</summary>
This page is a work in progress.

While this page contains unique info, there may be things that could be added to this page somewhere within the server messages of the [Fire Emblem Divorce Discord server](https://discord.gg/aP6xWBvCtQ) or the [old Discord server.](https://discord.gg/5ANBhPS) Please look at all resources & test things yourself first before asking questions in the [Fire Emblem Divorce Discord server.](https://discord.gg/aP6xWBvCtQ)

A breakdown of Skill.xml and relevant enums for fields. Much of the info here is tried & tested but you may run into mistakes, things that haven't been reported or not 100% accurate.

Regardless if you run into these things, we highly encourage you to double check everything written & edit the page!

While you can do a lot by editing this file, there's stuff you can only do with [code mods.](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading)
</details>

## Blank Skill Line
<details>
<summary>Click</summary>
A blank skill line for simple copy and pasting with default values from RutileMarmot/Hydra.

```
<Param Out="" Sid="SID_MonkeSeeMonkeDo" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
```

You can use this skill & edit as you follow along or you copy a similar skill to the one you have in mind & edit it so that it works the way you want it to.

Much of what is written here is applied in [wexiyeb618's Gamedata Edits](https://gamebanana.com/mods/495866) but we encourage you to look at other peoples mods. It's a great way to inspire yourself & learn how to make skills.

When you're adding new skills & they don't need to be anywhere else, to make it work with [Draconic Vibe Crystal: Runtime Randomizer + More,](https://gamebanana.com/mods/502630) make sure to put them to at the end of Skill.xml so the plugin can detect emblem stat bonuses properly. Skills should not be added in between Eirika's twin skills or Edelgard emblem gambits. New skills/Items are required to have a valid [MSID/MIID](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) and not be hidden to be in the randomization pool. The plugin should indicate any bad skills/items when randomizing.
</details>

## Fields
<details>
<summary>Click</summary>

| Group | Fields | 
|-------|--------|
| Naming | `Out` - Unknown & unused, its data type is PublicFile.<br><br>`SID` - A unique ID to identify and assign skills. If within the string after `SID_` matches the name of an `IconLabel`, that becomes the `IconLabel` of the skill.<br><br>**Total Possible Unique Skill/`SID`s: 4096**<br><br>`Name` - A Message ID to give the skill a name that will be displayed on UI. If you want your `IconLabel` to pop up during activation, all that is required is that a string is within `Name`, doesn't matter if Message ID doesn't exist. Time Crystal & just the [Battle Info Command Window](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/216994/), (not the Action Command Window) use this string.<br><br>`Help` - A Message ID to give the skill help text displayed to describe the skill's effects.<br><br>`CommandName` - A Message ID to give the skill a name in the Action Command Window (alongside Wait, Engage, etc) during battle.<br><br>`CommandHelp` - A Message ID to give the skill a brief description in the Action Command Window.<br><br>`CommandWarning` - A Message ID to give a notification when a command is selected and cannot be activated. Used for Hector's Piercing Glare. Only works with `Timing` 22 & 24.<br><br>[Click here to see how you get `Name`, `Help`, `CommandName`, `CommandHelp`, `CommandWarning` to show ingame.](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) |
| Grouping | `RootCommandSid` - The root command of a skill. Used for Corrin/Camilla's Dragon Veins. You select this skill command to access the branch skill commands which contain the actual skill affects. Mostly a dummy skill.<br><br>This skill will not show in the command menu if unit doesn't have at least 1 sub command.<br><br>Only works with `Timing` 21-23. Cannot have a `RootCommandSid` within a `RootCommandSid`.<br><br>If branch commands `SID`s are obtained through Skill.xml, may only show those commands if inserted in `SyncConditions`.<br><br>There's a difference between obtaining the `RootCommandSid` that syncs to the Branch Command `SID`s & just the Branch Command `SID`s via Item.xml `PassiveSids`.<br><br>For reasons currently unknown, when you obtain a `RootCommandSid` that syncs to their Branch Command `SID`s, you are able to use [Range_CountCommands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Commands) & it will work just fine.<br><br> When you obtain just Branch Commands & you have the `RootCommandSid`, you're forced to use [UnitSkillCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Commands) if you want to emulate [Range_CountCommands.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Commands) |
| Icons | [`IconKind`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconKind) & [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)<br><br>`IconBmap` - The icon used in the battle map on the bottom right of the tile the map character model is on. The same place where Poison icons are placed. The game just uses the pictures labeled as Effect Icons located [here](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) as `IconBmap`'s, but anything can be used as an `IconBmap`. As long as you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites). |
| Basic [Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Enums) | `Priority` - There are two ranges of `Priority` which do two different things & have different properties. If you edit the `Priority` of a skill currently active in a map, then [Reload game data,](https://github.com/Raytwo/Cobalt/wiki/Game-data-reload) then go back to the map, the game will freeze.<br><br>**`Priority` 1-50** - Skills like Speedtaker & Level Boost swap out sub-skills to increase in power work by being next to each other and in ascending priority order in Skill.xml.<br><br>Skills with higher priorities will override skills above it that have lower priority that isn't 0.<br><br>Used for upgrading skills such as Vantage to Vantage+. Leave at `0` if skill does not have an upgrade.<br><br>Individiual `SID`s are unable to `GiveSids` & `RemoveSids` at the same time if they belong to the same `Priority` group.<br><br>**Maximum Number Skill Groups: 255**<br><br>**`Priority` 100-255** - Used by Veronica's Book of Worlds. Allows skills to stack on top of each other instead of overriding the previous one.<br><br>[`Layer`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Layer) [`Order`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Order)<br><br>[`Cycle`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle) & [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life)<br><br>[`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) [`Frequency`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Frequency) [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| [Conditionals](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Conditionals) | `Condition` - What needs to be fulfilled in order for the skill to take effect. The game doesn't accept `Condition`s like these, maybe because the game can't check if two different Skill acts added together are greater than something? `(技 + 幸運) &gt;= 50`.<br><br>If you put a skill command in any type of `Condition` which is incomptible with the `Timing` or write it incorrectly, the skill will trigger/give/sync regardless. |
| Act Attributes | `ActNames` - What parameter about the skill/unit/enemy/etc will be modified by the skill. Each `ActName` is separated by a semicolon.<br><br>[`ActOperations`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - What operation will be done to `ActNames`. Separated by a semicolon.<br><br>`ActValues` - The value by which `ActNames` are modified by with respect to `ActOperations`. |
| Arounds | [`AroundCenter`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundCenter) [`AroundTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundTarget)<br><br>`AroundCondition` - Same as `Condition` but for an area around the `AroundCenter`.<br><br>`AroundName` - Same as `ActNames` but for an area around the `AroundCenter`.<br><br>[`AroundOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - Same as `ActOperation` but for an area around the `AroundCenter`.<br><br>`AroundValue` - Same as `ActValues` but for an area around the `AroundCenter`. |
| Gives/SID Manipulation | [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget)<br><br>`GiveCondition` - Conditions that must be fulfilled for `GiveTarget` to receive `GiveSids`. Copies what's written in `Condition`.<br><br>`GiveSids` - The `SID`s that will be given to GiveTarget. If `Timing`s 2-16 `SID`s contain `GiveSids` that raise or lower `EnhanceValue`.Stat, those specific SIDs are given after combat/staff use, like if they were given at `Timing="18"`.<br><br>If `Action` is above 0, most of the time, will give the other unit in combat (& staff use/dance?) the SID written here.<br><br>Can't during battle (& staff use/dance?) give other unit more than 1 `SID` in a `Priority` group in the 1-50 range.<br><br>`RemoveSids` - The SIDs that will be removed from `GiveTarget`. `Timing="20"` skills may not be able to be removed if inserted here.<br><br>`SyncConditions` - Conditions required to be met for `SyncSids` to be received by a unit.<br><br>Can't check for more than two skills & use more than one &#124;&#124; and &amp;amp;&amp;amp; in a condition within `SyncConditions`? <br><br>`SyncSids` - The SIDs that will be synced to a unit. Usually done in favor of `GiveSids` for Engage Attack bonuses. An individual `SID` can't sync to the same SID more than once.<br><br>`RebirthSid` - Unused. The skill set here is gained outside of combat (& staff use?) when the skill it's set in reaches the end of its `Life`.<br><br>There's something called Age which is related to this but is used for [code modding.](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading)<br>If skill matches cycle mask (combining multiple cycles into one value) then, Skill's Age + 1<br>If Skill's Life < Skill's Current Age then give Rebirth Skill and remove the skill from the array<br>Age gets updated by cycle. If Age is equal/greater than Life then give Rebirth<br><br>**Age Limit: 255**<br><br>`EngageSid` - Allows skills to be upgraded when engaging with an Emblem. Unknown how it fully works but is used to upgrade Eirika/Ephraim's Brace skills into Eclipse Brace.<br><br>`ChangeSids` - Allows skills to switch between other ones. Primarily used for Eirika and her skills. Whatever skill is written first left to right is the skill units will start with.<br><br>If there are more than two `SID`s within `ChangeSids`, the emblem equipped will automatically switch to a different character & skill start of each turn. |
| [Class Skill Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#class-skill-attributes) | `CooperationSkill` `HorseSkill` `CovertSkill` `HeavySkill` `FlySkill` `MagicSkill` `PranaSkill` `DragonSkill` |
| [Range Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Rangexml) | `AttackRange` - The attack range of Area of Effect skills. Defined in Range.xml.<br><br>`OverlapRange` - Range used for skills that overlap with terrain. The terrain set is defined in `OverlapTerrain`.<br><br>`OverlapTerrain` - Terrain that is set in the `OverlapRange`. Defined in Terrain.xml.<br><br>`ZocRange` - The range of the skill's Zone of Control.<br><br>[`ZocType`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ZocType) |
| Work Attributes | [`Work`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Work)<br><br>[`WorkOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - The mathmatical operation done on `Work`.<br><br>`WorkValue` - The value that the `WorkOperation` will be done to `Work`. |
| Misc. Attributes | [`Power`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Power)<br><br>`Rewarp` - The number of spaces a unit can warp. Used for Warp Ragnarok.<br><br>`Removable` - The number of spaces a unit can move. Used for Canter. Does not trigger when `Timing` 22-24 commands are used. <br><br>`VisionCount` - The number of doubles spawned. Used for Call Doubles.<br><br>`Cost` - The amount of Engage turn spent to use this skill. Used for the Combat Arts of Edelgard, Dimitri and Claude. |
| Movement Attributes | `MoveSelf` - The number of spaces a unit will move when using this skill. Used in Advance & Swap. Can allow self to move through walls. When integer is over 0, Smash effect is disabled.<br><br>`MoveTarget` - The number of spaces a target unit will move when using this skill. Used in Reposition. Can't allow target to move through walls if `Timing="21"`, but can if `Timing="22"`. When integer doesn't equal 0, Smash effect is disabled.<br><br>May only work during `Timing` 21-22.|
| Secondary Range Attributes | [`RangeTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#RangeTarget)<br><br>`RangeI` - The inner range of effect of the skill. `RangeI="0"` means it starts at the same tile as the target unit.<br><br>`RangeO` - The outer range of effect of the skill.<br><br>`RangeAdd` - Extends the range of `RangeTarget` by this many spaces. Used in Wind God.<br><br>`RangeExtend` - Extends the area of effect for `RangeTarget` by this many spaces. Used in Augment. |
| Efficacy Attributes | [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) [`Efficacy`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Efficacy)<br><br>`EfficacyValue` - The damage multiplier caused by this skill to `Efficacy` type. Commonly `3` for most effectiveness skills.<br><br>`EfficacyIgnore` - Ignores effectiveness damage from this value. |
| Bads | [`BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadState) & [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore) |
| Weapon Selection | [`WeaponProhibit`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#WeaponProhibit) |
| [Stat Enhancements](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) | `EnhanceLevel` `EnhanceValue.Hp` `EnhanceValue.Str` `EnhanceValue.Tech` `EnhanceValue.Quick` `EnhanceValue.Luck` `EnhanceValue.Def` `EnhanceValue.Magic` `EnhanceValue.Mdef` `EnhanceValue.Phys` `EnhanceValue.Move` |
| [Weapon Level Buffs](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Weapon-Level-Buffs) | `WeaponLevel.None` `WeaponLevel.Sword` `WeaponLevel.Lance` `WeaponLevel.Axe` `WeaponLevel.Bow` `WeaponLevel.Dagger` `WeaponLevel.Magic` `WeaponLevel.Rod` `WeaponLevel.Fist` `WeaponLevel.Special` |
| Leftover Attributes | `EquipIids` - Forces the equipment of a certain `IID`. Used commonly in some Engage Attacks such as Warp Ragnarok & Summon Heroes. Works with `Timing` 21-22. <br><br>[`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Effect)<br><br>`InheritanceCost` - The SP required to inherit the skill from an Emblem.<br><br>`InheritanceSort` - The position of a skill in the inheritance list. Lower values are higher on the list. |
| [Miscellaneous](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Miscellaneous) | [Skill Commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Commands) [Unit Status](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#UnitStatus)<br><br>[Noteworthy Skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Noteworthy-Skills) [Engage Attacks](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Engage-Attacks) [Not Dummy Skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Not-Dummy-Skills)<br><br> [To-Do List/Needs Testing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#To-Do-ListNeed-Testing)<br><br> [XML Symbols](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#XML-Symbols) [Basic Terminology](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Basic-Terminology) [Operators](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operators) [Common Math Functions](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Math-Functions) [Common Skill Data Types](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Skill-Data-Types) [Skill Command Translations](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Command-Translations) [Credits](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Credits) |
</details>

## Enums
<details>
<summary>Click</summary>

Various enums for fields. Not all enums are presented here as they are relevant to other xml datas in addition to Skill. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

</details>

### IconKind
<details>
<summary>Click</summary>

The type of icon, the default value is `0`. Used for effectiveness at a value of `1`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | [These](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211076/) [pictures](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211077/). |
| 1 | Efficacy | [The pictures labeled as Effectiveness Balloons.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) |
| 2 | Category | Unknown & unused. |
</details>

### IconLabel
<details>
<summary>Click</summary>

The icon the skill will use. Icons are automatically assigned by `SID` but this field can give a skill a different icon. Anything can be used as `IconLabel`, as long as its `IconKind="0"` and you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites).

If red Enemy Team gains skills with visible `IconLabel`s during battle, if they have room for it, it will show in the UI while they have it. Max 4.

<img alt="Enemy Team Obtaining Skill Icons" src="https://github.com/user-attachments/assets/5e83d607-9f43-400a-ba0b-85a685e73a53" />

If the `IconLabel` of a class skill has lower `Priority` & is syncing to a skill with higher `Priority`, & its `SyncConditions` are fulfilled, the `IconLabel`s' colors will be dulled, like how it is when a unit doesn't have enough SP to inherit a skill. When `SyncConditions` aren't fufilled, the `IconLabel` will only get its color back in Unit Details. The color will come back outside of Unit Details when a phase passes.  

<img alt="Skill_Icon_With_Dulled_Colors" src="https://github.com/user-attachments/assets/a3f90650-791c-453a-b964-26435e15740a" />

</details>

### Layer
<details>
<summary>Click</summary>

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
<summary>Click</summary>

When the skill will do its effects. Higher order means it will take priority over other effects. For example, Unit A attacks Unit B. Unit A has a skill to increase damage by 3 and Unit B has a skill that halves damage. If A's skill has a higher order than B, then the damage gained by the skill will NOT be halved.

This is important to keep track of if you have skills that affect the same [Skill Command](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Commands) during the same [`Timing`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)

The skills below have an `Order` that isn't 0.

| Value | Skills Used |
|-------|-------------|
| -10 | Quick Riposte, Pincer Attack |
| 10 | Poison Strike, Savage Blow, Seal (Stat), Spirit Strike, Speedtaker, Draconic Hex, Dreadful Aura, Attuned, Diffuse Healer(2), Battlewise, Flickering Flower, Flame/Poison Gambit, Raging Storm, Fallen Star, Adaptability, Level Boost, Soar[Dragon], Friendly Boost |
| 20 | `SID_チキ_ブレス` & class versions a.k.a. Tiki's engage weapon skills that sets terrain after battle. |
| 30 | Book of Worlds, Decisive Strike |
| 50 | (No Follow-up) skill which is synced to the skills in smash weapons & cannonballs Item.xml's `EquipSids`. |
| 60 | Brute Force |
| 65 | Staff Mastery, Healtouch |
| 70 | `SID_魔法ダメージ５０％` a.k.a. Echo Damage Reduction, `SID_杖回復量＋２０％` a.k.a. Augment Qi Adept bonus, Merciless, Golden Lotus |
| 75 | Healing Light, Diffuse Healer(1) |
| 85 | `SID_ダメージ１２０％` a.k.a. Quadruple Hit Dragon bonus, Great Aether(2), Lethality. `SID_確率被ダメ半減` damage halving skill found in Byleth's engage weapons, Aegis Shield, Thyrsus, & Rafail Gem. |
| 90 | Bane |
| 91 | `SID_敵エンゲージ技ダメージ軽減`, skill is found in God.xml `EngageSkills`, reduces Engage Attack damage by 20%. |
| 92 | Fell Barrier(2) other acting, Hold Out(2) & similar Enchanter skill other acting, Shield Gambit |
| 93 | Holy Stance, Unholy Stance, Reflect Phys.(Enchanter), Reflect Magic(Enchanter), Survival(Enchanter), Reflect effect |
| 94 | Hold Out(2) & similar Enchanter skill self acting, Fell Barrier(2) self acting
| 95 | `SID_火炎砲台` & chapter versions a.k.a. Flame Cannon stats, synced to `SID_手加減` which affects damage. Bond Breaker(+). |
| 97 | Lodestar Rush(2), Astra Storm(2)
| 99 | Pair Up, Mercy, Fallen Star(Effect) |
| 100 | Solar Brace, Eclipse Brace, Sol, Back At You |

</details>

### Life
<details>
<summary>Click</summary>

How long a skill last in accordance to its `Cycle`.

</details>

### Cycle
<details>
<summary>Click</summary>

When the skill is advanced in its `Life`. Tied to `Life`, **needs research.**

Determines when a skill expiration counter (starts at 0) should go +1. When this counter reaches the value determined in `Life`, the skill expires. E.g., `Cycle=”7” Life=”4”` means that a skill will expire after the unit with the skill initiated four battles.

Try adding +1 to `Life` if the skill isn't working the way the you want it to.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | If gained during chapter/skirmish, & ?`Priority` is below 1? skill can persist after chapter/skirmish is complete. When skill is gained during combat, staff use & dance, skill will remove itself after battle. |
| 1 | Map | Refers to the duration of a chapter. |
| 2 | PhaseBefore | Counter goes up at the beginning of turn. |
| 3 | PhaseAfter | Counter goes up at the end of turn. Is there a significant difference between `Cycle="2"` & `Cycle="3"`? |
| 4 | Fixed | Refers to when a unit finishes its action. Skill is removed at the end of phase or start of the next phase. |
| 5 | Engaged | Used in Attuned. Counts engage durations. |
| 6 | Battled | Counter goes up after every battle of the unit (unclear, needs research). If unit has no weapon or has weapon unequipped, no `Life` is removed? Staves cannot remove a `Life` of skills with this `Cycle`.  |
| 7 | BattledOf | Counter goes up after a battle the unit initiated. Staves cannot remove a `Life` of skills with this `Cycle`. If this or the `Cycle` right above & IgnoreEngageAttacking [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) are set, the Engage Attack will not remove a `Life`. |
| 8 | BattledDf | Counter goes up after a battle the foe initiated. |

</details>

### Timing
<details>
<summary>Click</summary>

When the skill activates or is in effect. [What is **Order**, **Action**, & **Attack**?](https://github.com/DivineDragonFanClub/Lythos/wiki/The-Art-of-Battle-%E2%80%90-Skills-and-Combat)

During combat (& staff/dance?) animation, a maximum of 6 `IconLabel`s can pop up at once.
<img alt="Timing_5_Max_Skill_Icons" src="https://github.com/user-attachments/assets/820d30b7-370e-4d9a-b40c-b761d9ac7a18" />

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Unknown/**Needs Testing** - The only significant difference known between this `Timing` & `Timing` 1 is that this Timing can be used as a [AssetTable condition?](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable#common-conditions) |
| 1 | Always | Skill is always active. Used in skills that affect [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements), skills that sync to skills that affect [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore) & Wind God. It doesn't seem `Timing="1"` is necessary for those type of skills to work.<br><br>Can't give skills to others in map. |
| 2 | BattleBefore | Skill can activate before battle calculations are taken into effect, and specifically used for Attack Speed related skills, such as Air Raid, Chaos Style, and the enemy-only Darting Blow and Darting Stance. |
| 3 | BattleDetail | Skill can activate just before battle calculations are done for the pre-battle information screen. Used for many skills, including Fairy-Tale Folk, Fair Fight, Share Spoils, etc. |
| 4 | BattleInvoke | **Needs testing.** Used in Hold Out, World Tree, Divine Speed, Echo, Let Fly & Great Sacrifice. |
| 5 | BattleStart | Activates at the start of battle, typically for checks used during damage calculations. Used in Merciless.<br><br>Very similar to `Timing="3"`, except when there is a skill icon attached, the icon will also fully show for the duration of the combat animation.<br><br>A maximum of 9 of these skill icons can be on screen. [Bottom picture.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)<br><br>If [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) doesn't equal 2, [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) can't equal 2. |
| 6 | OrderStart | **Needs testing.** Used in Moved To Tears, `SID_旋風`, skill that enables brave attacks for brave weapons, Wind Adept, Break Defenses sub skills, Engage Attacks & other.  |
| 7 | ActionStart | **Needs testing.** Frequently used in skills with the EnableChaining flag enabled, used in Momentum & Engage Attacks. [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)s can pop up at the start of chain attacks during this `Timing`. |
| 8 | AttackStart | **Needs testing.** On some skills that trigger before an Attack, like Sandstorm and Grasping Void. |
| 9 | AttackBranch | **Needs testing.** Used in ‘Divine Pulse’, Sure Strike, Fallen Star & Surge's equip skill. |
| 10 | HitBefore | Skill can activate just before a unit is about to be hit. Used in skills such as Smash+. |
| 11 | HitAfter | Skill can activate after unit is hit. Used in skills such as Hobble. Even though the Break status can be inflicted in other `Timing`'s, this specific `Timing` enables the Break text to show in the battle forecast & the Break animation. |
| 12 | HitAffect | Skill can activate as an additional effect during a hit. Used in skills such as Sol or Back At You.<br><br>Needs `ActNames`, `ActOperations` & `ActValues` in order for skill [`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Effect) to play. |
| 13 | AttackEnd | Skill can activate after an Attack has finished. Used only in Break Defense. |
| 14 | ActionEnd | **Needs testing.** Unused on any skills in Version 2.0.0. Activates probably after an Action is finished? |
| 15 | OrderEnd | **Needs testing.** Used exclusively in Alacrity. Activates after an Order is finished? |
| 16 | BattleEnd |**Needs testing.** Unused on any skills in Version 2.0.0. |
| 17 | BattleResult | Skill activates after battle finishes, effects after battle exp/item gain. Used in skills like ‘Void Curse’ and the ‘Get 500G’ type skills. |
| 18 | BattleAfter | Usually used for skills that have after battle effects like Draconic Hex, Dreadful Aura, and Savage Blow. Can execute `ActNames` & `AroundName` at the same time. |
| 19 | Around | Skill activates when condition occurs around the unit after battle/staff use. Used in skills such as ‘Get Behind Me’.<br><br>If you want to make a skill like Speedtaker using this `Timing`, you have to give a near copy of this skill, (it still needs a different `SID`) & the stat buff for each copy. [Example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-19-Data-Block)<br><br> The skill can trigger up to 6 times in a phase.<br><br>Can't execute `ActNames` & `AroundName` at the same time, if both can execute, will only execute `ActNames`. |
| 20 | Support | Skill is active constantly (assuming conditions are fulfilled), providing support to nearby allies. Used in skills such as ‘Mentorship’.<br><br>A maximum of 11 Skill Effect Icons can be shown at a time. [Picture.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-20-Picture)<br><br>Skills given only if unit[s] are within range, if not in range, then no more given skill.<br><br>The game will prioritize showing skill icons that are located higher in the Skill.xml file, if you go over 11 Skill Effect icons.<br><br> Cannot give a skill with a `Timing` of 20 or over.<br><br>In order for a Skill Effect Icon to show up on the top left, a skill with `Timing="20"` has to have a skill in its `GiveSids`. The skill given can be a skill that does nothing.<br><br>In order to show Skill Effect icon when Item with Item.xml [`UseType="31"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#itemdata) is used, the `Timing="20"` `SID` must be written in that item's Item.xml `GiveSids`. Can't show Skill Effect icon when obtained through this method by `GiveSids` or `SyncSids` in Skill.xml.|
| 21 | BattleCommand | Skill is activated when using a specific command menu selection that affects combat. Typically for combat art skills and gambits. Used in skills such as ‘Echo’, ‘Flame Gambit’ and ‘Run Through’.<br><br>If you want to give skills that last more than a battle, you need the skill within the `GiveSids` of the `Timing="21"` skill to be the skill that gives the skill that lasts more than just a battle. [Example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-21-Data-Block) |
| 22 | ActionCommand | Skill is activated when using a specific command menu selection that forces the unit to commit an action. Another unit must be in range in order for command to show up. Typically for movement/reposition skills. Used in skills such as Swap, Shove & Pivot.<br><br>When [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) doesn't equal 1 or 2, the skill can be used against anyone & the battle forecast will show the combat forecast against that unit, but they don't actually fight. You can't disable this through XML edits but you can make the skill so that the forecast doesn't show them fighting each other. This is through giving the unit themselves a skill that affects the battle forecast. This seems to be the only type of skill that can be given to self using this `Timing`.<br><br>Can't check if stats like Defense are specific range of numbers? |
| 23 | OverlapCommand | **Needs testing.** Skill is activated when using a specific command menu selection that affects nearby tiles. Used in Corrin/Camilla’s Dragon Veins.<br><br>Can't give skills using this `Timing`. Can't be used if `OverlapRange` has Emblem Energy tile within range.<br><br>Only checks for `Condition`s if https://github.com/UndertaleAlphys/DragonVeinFix is installed. |
| 24 | SupportCommand | Skills with this `Timing` must have their [`Target="2"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) in order to work. With workarounds, just with XML edits, we're able to give skills to foes.<br><br>[An example that mantains the range preview while only giving skills to foes after use.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-24-Data-Block-1)<br><br>[An example that maintains the range preview while only giving skills to foes & allies after use.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing-24-Data-Block-2)<br><br>Skill is activated when using a specific command menu selection that affects the unit &/or nearby allies. Even if [`GiveTarget="1"`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) will give skills to allies if `RangeO` is at least 1.<br><br>Used in Byleth’s ‘Instruct’ skills & ‘Shield Gambit’. |
| 25 | FixedNone | **Needs testing.** Skill is activated after the unit waits without attacking or using an item. Used in ‘Lifesphere’ & Alfred’s ‘Self-Improver’.<br><br>If `SID` has this or 26 as its `Timing`, with the Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) active, it disables those skills from triggering. |
| 26 | FixedDone | Skill activates after unit acts or waits only on their own phase, and conditions are filled.<br><br>Used in ‘Quality Time’, ‘Groundswell’ and ‘Lost & Found’.<br><br>Can't `RemoveSids` no matter what the [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) is set as?<br><br>Even if [`GiveTarget="1`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) will `GiveSids` to not just self, but the appropriate units within its range.<br><br>If unit has no weapon equipped, skills given during this `Timing` that negatively affect [`EnhanceValue.Quick`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) will reduce it but it won't have the Speed stat red or have a red arrow beside it in Unit Details.<br><br>Staves may only be able to give skills to multiple units on map using this `Timing`? |
| 27 | PhaseStart | Activates skill at the start of the unit's turn only during their own phase. Used in ‘Curious Dance’ and ‘Fell Spirit’.<br><br>Can't `GiveSids` or `RemoveSids` if [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) doesn't equal 1.<br><br>If you want `IconLabel` to pop up during this `Timing` but rest of skill is dummy, you must have `GiveTarget="1"` and have a skill in at least `GiveSids` or `RemoveSids`. Will pop up even if unit doesn't have skill in `RemoveSids`.  |

###### Timing 20 Picture

A maximum of 11 Skill Effect Icons can be on screen per unit.
<img alt="Timing 20 Max Skill Icons" src="https://github.com/user-attachments/assets/a67b447d-9c42-4020-8d77-0d859c0976a6" />

###### Timing 21 Data Block

`SID_Plus5Speed_ThenGive_Minus5Speed__For1Turn_AfterBattle` is the `SID` that gives the skill that lasts more than the battle, not `SID_BattleCommand_Plus5Speed_ThenGive_Minus5Speed_For1Turn_AfterBattle`.

```
			<Param Out="" Sid="SID_BattleCommand_Plus5Speed_ThenGive_Minus5Speed_For1Turn_AfterBattle" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="21" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Plus5Speed_ThenGive_Minus5Speed__For1Turn_AfterBattle;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Plus5Speed_ThenGive_Minus5Speed__For1Turn_AfterBattle" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="2" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="攻撃速度;" ActOperations="+;" ActValues="5;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Minus5Speed_For1Turn;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Minus5Speed_For1Turn" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="2" Life="1" Timing="1" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="512" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="-5" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

###### Timing 24 Data Block 1

When command is used, minus 5 speed to foes within two spaces.

```
			<Param Out="" Sid="SID_Timing24Command_Give_Foes_Skill" Name="MSID_Name" Help="MSID_H_Name" CommandName="MSID_Name" CommandHelp="MSID_H_Name_CMD" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="24" Target="2" Frequency="0" Stand="0" Action="0" Condition="周囲の敵数(2) &gt; 0" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_Trigger_Give_Foes_Skill_AfterAction_OfficallyEnds;" RemoveSids="SID_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds;" SyncConditions="" SyncSids="SID_Give_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds;SID_Give_Foes_Skill_AfterAction_OfficallyEnds;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="2" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用ステータス下降" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Give_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="26" Target="2" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="4" Life="2" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />						
			<Param Out="" Sid="SID_Trigger_Give_Foes_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="4" Life="2" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Give_Foes_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="26" Target="1" Frequency="0" Stand="0" Action="0" Condition="スキル所持(&quot;Trigger_Give_Foes_Skill_AfterAction_OfficallyEnds&quot;) &amp;&amp; スキル所持(&quot;DisableAllies_Give_Foes_Skill_AfterAction_OfficallyEnds&quot;) == 0" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_Minus5Speed_For1Turn;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Minus5Speed_For1Turn" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="2" Life="1" Timing="1" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="512" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="-5" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

###### Timing 24 Data Block 2

When command is used, minus/plus 5 speed to foes/allies within two spaces.

```
			<Param Out="" Sid="SID_Timing24Command_Give_FoesAndAllies_Skill" Name="MSID_Name" Help="MSID_H_Name" CommandName="MSID_Name" CommandHelp="MSID_H_Name_CMD" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="24" Target="2" Frequency="0" Stand="0" Action="0" Condition="周囲のユニット数(2) &gt; 0" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;" RemoveSids="SID_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;" SyncConditions="" SyncSids="SID_Give_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;SID_Give_Foes_Skill_AfterAction_OfficallyEnds;SID_Give_Allies_Skill_AfterAction_OfficallyEnds;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="2" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用ステータス上昇" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Give_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="26" Target="2" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="4" Life="2" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />						
			<Param Out="" Sid="SID_Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="4" Life="2" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Give_Foes_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="26" Target="1" Frequency="0" Stand="0" Action="0" Condition="スキル所持(&quot;Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) &amp;&amp; スキル所持(&quot;DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) == 0" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_Minus5Speed_For1Turn;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Minus5Speed_For1Turn" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="2" Life="1" Timing="1" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="512" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="-5" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Give_Allies_Skill_AfterAction_OfficallyEnds" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="26" Target="2" Frequency="0" Stand="0" Action="0" Condition="スキル所持(&quot;Trigger_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) &amp;&amp; スキル所持(&quot;DisableAllies_Give_FoesAndAllies_Skill_AfterAction_OfficallyEnds&quot;) == 0" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_Plus5Speed_For1Turn;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="2" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Plus5Speed_For1Turn" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="2" Life="1" Timing="1" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="5" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

</details>

### Target
<details>
<summary>Click</summary>

Who the skill will affect. Relative to the skill owner.

| Value | Term | Description |
|-------|------|-------------|
| 0 | Target | Sometimes means self & sometimes means all. |
| 1 | Enemy | Targets an enemy. |
| 2 | Friend | Targets allies only on unit's own team. If `RangeI="0"`, also affects self. |
| 3 | Destroy | Targets destructible terrain. See Ike’s Demolish. |
| 4 | Pierce | Targets a line of enemies. See Sigurd’s Override. |
| 5 | Range | Targets enemies at range. See Corrin’s Torrential Roar, Soren’s Cataclysm. |
| 6 | Around | Targets the space around the skill user. See Camilla’s Dark Inferno. |
| 7 | Overlap | Targets the space the skill user is currently on. See Corrin’s Dragon Vein for most movement types. |

</details>

### Frequency
<details>
<summary>Click</summary>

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
<summary>Click</summary>

Skill may require a certain side to initiate action to activate.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who initiates action. |
| 1 | Offense | Skill activates if unit initiates action. |
| 2 | Defense | Skill activates if foe initiates action. |

</details>

### Action
<details>
<summary>Click</summary>

Skill's activation may be dependent on who is attacking & (using staff & dancing?)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who is attacking (& using staff/dancing?) |
| 1 | Offense | Skill activates during unit's attack (& staff use/dance?) |
| 2 | Defense | Skill activates during foe's attack (& staff use/dance?) |

</details>

### Conditionals
<details>
<summary>Click</summary>

The condition field is the second most important/complicated attribute type a skill can have. It determines the conditions required for the skill to activate, if any. If the logical expression listed in the condition field is TRUE (fulfilled), the skill will be able to activate.<br>

The conditional field can be as complicated or simple as required, there are also often multiple ways to get the same result. It can involve multiple logical operators, such as AND, OR, NOT and more. The condition attribute can also be left empty if you’d like your skill to always be active - an empty conditional is typically used in stat boosting skills like Speed +3.<br>

**Condition**

Because the condition field is essentially a logical expression there are seemingly infinite possible usages of the attribute; trying to list all possible usages is pointless. Instead, some examples of increasing complexity will be broken down to illustrate the basic format for conditionals, as well as the basic process required to translate and understand them on your own. 

<p style="text-align: center;">—————</p>

Example 1: Unyielding (`SID_不屈`)<br>
At start of player phase, if HP is 20% or less, restores 20% of unit's max HP.

The conditional for this skill is:<br>
<p style="text-align: center;">Condition="HP*100 &amp;lt;= MaxHP*20"</p>

As a reminder, in XML &lt; is ‘<’. This and more are defined at the bottom of this document.

In programming, the ‘<=’ operator means ‘less than OR equal to’.

The operator ‘*’ is for multiplication.

Essentially, the condition takes the unit’s current HP and turns it into a percentage by multiplying it by 100. Multiplying the MaxHP by 20 does the same, but only returns 20% of the total value. Knowing this, the condition could be translated to:
<p style="text-align: center;">HP% <= MaxHP20%</p>
In plain English, this means:

<p style="text-align: center;">If the current HP% is Less than or Equal To 20% of unit MaxHP<br>
If this condition is met, the skill will activate. 

<p style="text-align: center;">—————</p>

Example 2: Break Defenses (`SID_ブレイク時追撃`)<br>
If unit's attack breaks foe, unit makes an extra attack at 50% damage.

The conditional for this skill is:
<p style="text-align: center;">Condition="攻撃結果(ブレイク) &amp;amp;&amp;amp; スキル所持(&amp;quot;追撃不可&amp;quot;) == 0"</p>

Cleaned to be more readable: (these changes have to be reverted to work in-game)
<p style="text-align: center;">Condition="攻撃結果(ブレイク) && スキル所持(“追撃不可”) == 0"</p>

You’ll notice that there is Japanese text in this conditional. The variable names in this game are all in Japanese, you can find translations for them [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml) (Thank you, Araragi)

Translating the variable names we get: (again these changes would have to be reverted)
<p style="text-align: center;">Condition=”BattleSceneResult(Break) && UnitSkill(“Cannot Follow Up”) == 0”</p>

If you have basic programming knowledge you can probably infer how this skill works already. Even if you don’t, you should try and understand it yourself before reading on.

You can typically identify logical operators as they consist of two repeating symbols. Again, these are defined in full at the bottom of this document, with other common term definitions, under the Miscellaneous section. As a reminder:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; - &nbsp;&nbsp; && is a logical AND, which requires the connected operands to be true before it also returns TRUE

In this instance, both the first and second sections of the conditional must be true for the && to return true.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  -  &nbsp;&nbsp; == is an equality operator that requires the connected operands to be equal before it returns TRUE

In this instance, the unit must not have the skill “Cannot Follow Up” for the == to return true. 

It’s important to understand that, generally speaking, 0 = FALSE and 1 = TRUE.
 
The function UnitSkill(“Cannot Follow Up”), which checks whether the unit has a corresponding skill, will output a 0 (FALSE) or a 1 (TRUE).

Finally, you should understand why “Cannot Follow Up” must be enclosed with quotation marks while Break does not. ‘Cannot Follow Up’ is a reference to another skill, and is thus a string. Break is, instead, a named value in the code and doesn’t require quotation marks.  

So re-examining the translated conditional, in plain english it reads:<br>
<p style="text-align: center;">If battle results in a break AND the unit does not have the skill “Cannot Follow Up”<br>
If this condition is met, the skill will activate.</p>
</details>

### Operation
<details>
<summary>Click</summary>

If editing Skill.xml, ignore Value.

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
<summary>Click</summary>

[s8] Defines the center of the skill’s area of effect (AOE), of where `AroundName`, `AroundOperation` and `AroundValue` will occur.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | There is no AOE center. (Set for non-aoe skills) |
| 1 | Self | AOE centered around the unit. |
| 2 | Target | AOE centered around the enemy. |
| 3 | Link | AOE centered around linked unit. See Attuned. |

</details>

### AroundTarget
<details>
<summary>Click</summary>

[s8] Defines the target of skill’s area of effect (AOE)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | AOE affects no one. (Set for non-aoe skills). |
| 1 | Friend | AOE only affects allied units. |
| 2 | Enemy | AOE only affects enemy units. |
| 3 | Both | AOE affects all units within range. |

</details>

### GiveTarget
<details>
<summary>Click</summary>

The target of `GiveCondition`, `GiveSids` & `RemoveSids`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Usually follows whatever the [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) of the skill is, if [`Target="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target), then the skill[s] within `GiveSids` are given/removed to/form enemies, etc... |
| 1 | Self | Skill is given/removed to/from the current unit. |
| 2 | Chain | Skill is given/removed to/from units participating in user’s combat via chain attack. Used exclusively in ‘All for One [Dragon]’. Only works if `SID` has their [`Timing="5"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) |
| 3 | Around | **Needs testing.** Gives/removes skill to/from target (can be self), and those around target. Used in ‘Dreadful Aura’, ‘Attuned’ and ‘Racket of Solm’. |
| 4 | Dance | **Needs testing.** Gives/removes skill to/from target if target is the recipient of a dance. Used exclusively in ‘Special Dance’. |

</details>

### Class Skill Attributes
<details>
<summary>Click</summary>

Skills defined under these attributes will overwrite the parent skill, dependent on the unit type (battle style). This generally applies to Engage skills and Engage attacks, though Dragon Veins are an example outside this general situation (though they are both Sync skills).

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

If you want the "Type Bonus!" text to display with inherited skills, use the appropiate `SyncConditions` to sync to the class type bonus skills that have higher `Priority`. Then, have a dummy skill (which doesn't need to be connected to the base skill) that has the class type bonus skills in the correct `ClassTypeSkill` identifier. See data block below if confused. Found by `Alphys`.

Made by `Alphys`.

```
			<Param Out="" Sid="SID_重唱" Name="MSID_Echo" Help="MSID_H_Echo" CommandName="MSID_Echo" CommandHelp="MSID_H_Echo_CMD" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="21" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_重唱_発動演出;SID_魔法ダメージ５０％;" RemoveSids="" SyncConditions="戦闘スタイル == 魔法スタイル;戦闘スタイル == 竜族スタイル;" SyncSids="SID_重唱_魔法;SID_重唱_竜族;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="33554432" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="959" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エンゲージスキル" InheritanceCost="1000" InheritanceSort="100" />
			<Param Out="" Sid="SID_重唱_魔法" Name="MSID_Echo" Help="MSID_H_Echo_Magic" CommandName="MSID_Echo" CommandHelp="MSID_H_Echo_Magic_CMD" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="重唱" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="21" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_重唱_発動演出;SID_魔法ダメージ６０％;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="33554432" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="959" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エンゲージスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_重唱_竜族" Name="MSID_Echo" Help="MSID_H_Echo_Dragon" CommandName="MSID_Echo" CommandHelp="MSID_H_Echo_Dragon_CMD" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="重唱" IconBmap="" Priority="3" Layer="0" Order="0" Cycle="0" Life="0" Timing="21" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_重唱_発動演出;SID_魔法ダメージ６０％;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="33554432" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="959" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エンゲージスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_重唱_Dummy" Name="MSID_Echo" Help="MSID_H_Echo" CommandName="MSID_Echo" CommandHelp="MSID_H_Echo_CMD" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="重唱" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="SID_重唱_魔法" PranaSkill="" DragonSkill="SID_重唱_竜族" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

</details>

### Range.xml
<details>
<summary>Click</summary>

Range.xml visual representation using the eight value parameters for each row. Thanks `ZS`!

1 - self, tile that in base game isn't affected by attack or terrain effect.

2 - enemy, tile that typically is the target of an attack or terrain effect (generally flames, water, ice pillar).

3 - friend, tile that in base game is the target of a non-offensive terrain effect.

4 - both, tile that in base game is used as a centre tile affected by attack or terrain effect

N.B. for some reason the Glow overlap range for Dark Inferno is classified as type 2, but that may be because it's paired with the attacking range of Dark Inferno

```
Roy Blazing Lion Attack
22200000
01000000

Roy Blazing Lion Attack (Dragon)
22200000
22200000
01000000

Roy Blazing Lion [Flames] Terrain
22200000
22200000
22200000
01000000

Roy Blazing Lion [Flames] Terrain (Mystical)
22222000
22222000
02220000
00100000

Ike Great Aether Endurance Attack
00200000
02220000
22122000
02220000
00200000

Ike Great Aether Endurance Range [Terrain Clearing]
00200000
02220000
22422000
02220000
00200000

Corrin Dragon Vein (Backup) [Stone Pillars]
33300000
34300000
33300000

Corrin Dragon Vein (Cavalry) [Water]
02020000
20202000
02020000
20202000
00100000

Corrin Dragon Vein (Covert) [Fog]
33300000
34300000
33300000

Corrin Dragon Vein (Armored) [Vines]
33300000
34300000
33300000

Corrin Dragon Vein (Flying) [Glow]
00300000
03330000
33433000
03330000
00300000

Corrin Dragon Vein (Mystical) [Flames]
02220000
02220000
02220000
00200000
00100000

Corrin Dragon Vein (Qi Adept) [Ice Pillar]
22200000
22200000
01000000

Corrin Torrential Roar Attack [Water]
20000000
20000000
20000000
10000000

Corrin Torrential Roar Attack (Dragon) [Water]
20000000
20000000
20000000
20000000
10000000

Flame Cannon Attack Range [Flames]
00200000
02220000
22422000
02220000
00200000

Let Fly [Cannoneer]
00200000
02420000
00200000

Sample 1 [unused?]
22222000
02220000
00200000
00100000

Sample 2 [unused?]
00200000
02220000
22122000
02220000
00200000

Adjacent [used for Clear the Way]
00200000
02420000
00200000

Diagonal [used for Piercing Glare]
02020000
00400000
02020000

Individual [used for Book of Worlds - Book II: Flame, Groundswell, and the terrain effect of Miasma Breath]
00400000

Flame Gambit [Flames]
02220000
02420000
02220000

Camilla Dragon Vein (Backup) [Stone Pillars]
03330000
03330000
03330000
00400000

Camilla Dragon Vein (Cavalry) [Water]
00200000
02220000
22422000
02220000
00200000

Camilla Dragon Vein (Covert) [Smoke]
02220000
02220000
02220000
00400000

Camilla Dragon Vein (Armored) [Vines]
03330000
03330000
03330000
00400000

Camilla Dragon Vein (Flying) [Glow]
33333000
03330000
00300000
00400000

Camilla Dragon Vein (Mystical) [Flames]
00200000
02220000
22422000
02220000
00200000

Camilla Dragon Vein (Qi Adept) [Frost]
03330000
00100000

Tiki Breath Extra Attack
02220000
00000000
00100000

Tiki Breath Terrain Placement [Flames]
00200000
00100000

Tiki Breath Terrain Placement (Dragon) [Fog]
20002000
02020000
00100000

Tiki Breath Extra Attack (Flying)
02220000
02220000
00000000
00100000

Tiki Breath Terrain Placement (Flying) [Flames]
00200000
00200000
00100000

Soren Cataclysm
00200000
02420000
00200000

Soren Cataclysm+
02220000
02420000
02220000

Camilla Dark Inferno [Flames]
02020200
00202000
02010200
00202000
02020200

Camilla Dark Inferno (Dragon) [Flames]
02020200
00222000
02212200
00222000
02020200

Camilla Dark Inferno+ [Flames]
02222200
02202200
02010200
02202200
02222200

Camilla Dark Inferno+ (Dragon) [Flames]
02222200
02222200
02212200
02222200
02222200

Camilla Dark Inferno Glow Placement (Qi Adept)
00200000
02120000
00200000

Miasma Domain [Miasma]
00022000
00222200
02222220
02242220
00222200
00022000

Frost Domain [Frost]
00020000
00222000
02242200
00222000
00020000
```

</details>

### ZocType
<details>
<summary>Click</summary>

The enum that determines what happens in `ZocRange`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | CostMin | Movement cost through the zone of control is reduced to 1. (See Clear the Way).  |
| 2 | CostMax | Unsure if this sets the zone of control to have movement costs be an absurdly high value of say 100, or something else. |
| 3 | NotMove | Prevents enemies moving to the spaces of the zone of control. See Piercing Gaze. |

</details>

### Work
<details>
<summary>Click</summary>

This value determines what will be done by `WorkOperation` and `WorkValue`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | ItemHealScale | Modifies healing done by items **(or skills? Needs Testing).** Used exclusively in Celine’s ‘Gentle Flower’. |
| 2 | JobGrowChange | Modifies growth rates given by the unit's class. Used exclusively in Jean’s ‘Expertise’.<br><br> Interacts weirdly if unit also has skill with `EnhanceLevel` above 1 & with BasisSkill [Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) set. Will show some [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) as blue numbers with blue arrows beside them in Unit Details, if unit has high enough growth rates in those [`EnhanceValue.`Stats?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) See picture below. |
| 3 | TotalGrowChange | Modifies either personal growth rates or combined personal+class growth rates (super likely to be the latter but requires research for confirmation). Used exclusively in Tiki’s ‘Starsphere’. |

<img alt="Interaction - JobGrowChange - BasisSkill - EnhanceLevel" src="https://github.com/user-attachments/assets/8000ad2e-9ffa-4257-bbd6-137ceb28c079" />

</details>

### Power
<details>
<summary>Click</summary>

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
<summary>Click</summary>

The weapon `Kind` that will be targeted by `RangeAdd` and `RangeExtend`. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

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

### Flag
<details>
<summary>Click</summary>

A value used to determine various effects, uses and properties of skills. Typos in flag names such as `OnlyRecvoerRod` are intentional and are representative of what is obtained from the game itself. Flags can be combined.

| Value | Term | Description |
|-------|------|-------------|
| 1 | Invisible | When this flag is set, the skill will not show its icon, name or display visually upon activation. Normally skills display at the moment of activation (a pop-up alongside an action), or a persistent visual indicator (such as the Normal mode specific Hit/Avo -X skills).<br><br>Many skills with multiple components use this flag so popups do not appear after each sub-skill’s condition is satisfied.<br><br>Sometimes this doesn't stop the skill from showing it's icon, in order to stop that fully, check the [`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Effect) section. |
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
| 16384 | IgnoreTraining | The function of this flag requires more research. Disables the skill during Arena battles in the Somniel. It is set on a variety of different skill types:<br><br>Staff Mastery (and affecting both the healing and offensive staff type’s sub-effects), Roy’s Hold Out, Corrin’s Draconic Hex, many personal skills (it doesn’t affect Etie’s, DIamant’s, Zelkov’s, Kagetsu’s, Rosado’s, Goldmary’s, Panette’s Lindon’s, or Saphir’s), the Halberdier’s Pincer Attack, the Royal Knight’s Reforge, the Berserker’s Smash+, the General’s Swap, the Great Knight’s Allied Defense, the Paladin’s Pivot, the Wolf Knight’s Hobble, the Griffin Knight’s Clear The Way, the Wyvern Knight’s Air Raid, the Thief’s Pass, the Sage’s Spell Harmony, the Martial Master’s Diffuse Healer, the High Priest’s Self-Healing, the Divine Dragon’s Divine Spirit, the Fell Child’s Fell Spirit (and the enemy specific Dark Spirit for that class and Fell Monarch / Great Fell Dragon), the Sleipnir Rider’s World Tree, the Dancer’s Special Dance, Seliph Bond Ring’s Battlewise, Deirdre Bond Ring’s Renewal, Lissa Bond Ring’s Healtouch, Eliwood Bond Ring’s Draw Back, Mia Bond Ring’s Shove, Edelgard Bond Ring’s Flickering Flower, Dimitri Bond Ring’s Paraselene, Claude Bond Ring’s Wind God, Alfonse Bond Ring’s Spur Attack, the effects from Fensalir and Noatun, Tiki’s Lifesphere, Hector’s Piercing Glare and Adaptability, Camilla’s Decisive Strike, Tiki’s Breath effects, and the pseudo-Hold Out effect form the Enchanter’s Item Surge on Meals. |
| 32768 | IgnoreTraial | The function of this flag requires more research. Disables the skill during “Trial” maps such as the Tempest Trials.<br><br>It is set on お金入手_500G / _1000G Gain 500G / 1000G effects from Anna’s Make A Killing (the flag is also present on Anna’s personal itself) and Leif’s Covert Quadruple Hit respectively, and Byleth’s Lost and Found. |
| 65536 | IgnoreSimulation | This flag appears to be set on skills that force 0% or 100% Hit or Crit, but not related to Engage Attacks.<br><br>Most of these skills are hidden (or a given skill from items such as the Rafail Gem), though it also is set on Finn Bond Ring’s Miracle.<br><br>These skills do not display their effect on the battle forecast. |
| 131072 | ExclusiveDance | This flag is set on the Dancer’s Special Dance. Its exact function needs more research. |
| 262144 | RevengeAutoEquip | This flag is set on Leif’s Adaptable. Allows automatic weapon swap while defending. Determines the best weapon using the following criteria:<br><br>1. Allows the user to counterattack<br><br>2. Has weapon triangle advantage, or at least does not have disadvantage.<br><br>3. Deals bonus damage.<br><br>4. Has the highest combined might, hit, crit, avoid, and dodge<br><br>5. Has the highest position in the user's inventory.<br><br>[Source.](https://fireemblemwiki.org/wiki/Adaptable)|
| 524288 | SwapOrder | This flag is set on Leif’s Vantage, Lyn’s Alacrity, and Hector’s Storm’s Eye+ (the Vantage effect specifically).<br><br>Needs a bit more research to confirm, but it appears to reverse the intended order of upcoming attack progression (Vantage activates at battle start, while Alacrity activates at the end of the attacking unit’s first attack). |
| 1048576 | InterruptOrder | This flag is set on Marth’s Break Defenses.<br><br>The exact function needs more research; in lieu of the skill itself adding an extra combat round, is it forcing an additional combat round of the attacking unit’s before combat progression continues as expected? |
| 2097152 | ContinueBattle | This flag is currently unused, and needs more research regardless. **Forces the current combat to occur again, respecting the Condition field of the skill the flag is on. Unit and foe attack again using current stats, and prevents either from dying during the “first” combat, allowing them to attack during the Continued combat even after taking a fatal blow. Skills that reference a certain attack number will not trigger again in this combat, since the attack counts are also continued from the first combat. Only one skill can Continue a battle each combat, and the rest will simply not trigger, even if they would also do something else alongside Continuing the battle. Confirmation on all of this would be nice, as these are just my findings. ~Erin Rose** |
| 4194304 | ForceLateOrder | This flag is set on the スマッシュ Smash property skill (that great weapons have) and Tiki Breath skills; these all have the 追撃不可 Cannot Followup property skill. As per description, this forces the unit with this skill to always attack last in combat if the user initiates combat.<br><br>For some reason, having this flag enabled in the Smash property skill causes the game to always follow the rules of the スマッシュ skill if the Smash effect is used elsewhere. You can remove this restriction by editing `SID_スマッシュ`, remove the flag and insert a skill with this flag using [`GiveTarget="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) & `GiveSids`. [Example.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ForceLateOrder-Flag-Data-Block)<br><br>Credits to Deklou for finding this, they applied it [here.](https://gamebanana.com/mods/488454) |
| 8388608 | EachSupport | This flag is set on Vander’s Alabaster Duty, Clanne’s Verdant Faith & Framme’s Crimson Cheer.<br><br>It appears to function as follows: if the unit with the flag-active skill gives another unit another skill via GiveSids, the unit giving the skill will also receive it. If one unit gives another unit a skill through GiveSids, gives skill to both units (Vander/Clanne/Framme personals)<br><br>Doesn't share [`EfficacyIgnore`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Efficacy) |
| 16777216 | Reactable | This flag is set on Edelgard’s Raging Storm (the trigger effect) and Houses Unite+ (the move again effect). Think of it as a Galeforce enabling flag.<br><br>When this flag activates/is active, it prevents [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) 25-26 skills from triggering, it may be more accurate to say your action is prolonged rather than being granted another action.<br><br>If a unit has a [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) 21 or 24 skill that gives a Reactable skill & a [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill with that gives different skills active at the same time, the [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill won't give skills. |
| 33554432 | Remagicable | This flag is set on Celica’s Echo. Allows a second combat action but second action forces unit to use to use tomes.<br><br>Echo command will show when foe is within equippable weapon range, but when `RootCommandSid` is set, Command will show constantly when `RootCommandSid` is selected. You can likely bring this property back with skill commands.|
| 67108864 | BeforeMove | This flag is set on Roy’s Advance. This appears to allow movement prior to combat (as opposed to say the Swordmaster’s Run Through or Dimitri Bond Ring’s Paraselene). |
| 134217728 | AllowChainAttack | This flag is set on the チェインアタック許可 Can Chain Attack property skill. Pretty straightforward. |
| 268435456 | AllowChainGuard | This flag is set on the チェインガード許可 Can Chain Guard property skill. No prizes for guessing what this does.<br><br>When Chain Guard triggers, the Calculator.xml `Param` `チェインガードダメージ` executes its `Function`.  |
| 536870912 | AllowEngageGuard | This flag is set on Lucina’s Bonded Shield. As you’d expect, allows a unit to take a hit similar to Chain Guard, but with the Bonded Shield perk of taking no damage.<br><br>Can activate an unlimited number of times per turn. <br><br>Only active when the enemy initiates combat.<br><br>If unit that has the Bonded Shield skill has the skill active but is broken, skill can't activate.<br><br>If you edit the game so that you're able to be broken on player phase. Unit will not be able to access the Bonded Shield Command. Requires unit to be engaged (needs confirmation)<br><br>When Dual Guard triggers, the Calculator.xml `Param` `エンゲージガードダメージ` executes its `Function`.  |
| 1073741824 | ForceChainAttack | This flag is set on the 強制チェインアタック１マス / ２マス / ３マス Force Chain Attack Within 1 / 2 / 3 Spaces skills, that are associated with Chrom’s Giga Levin Sword+ (the Chain Attack effect), and Lucina’s All For One (with the 3 range being specific to Dragon type).<br><br>This as expected forces all (allied) units within the defined radius to participate in a Chain Attack. |
| 2147483648 | JoinChainAttack | This flag is set on Lucina’s Dual Assist, the Divine Paralogue specific version of Robin’s Other Half, and what appears to be a pack attack skill for Phantom Wolves.<br><br>This allows the unit with this flag-active skill to participate in a chain attack outside of their standard attack range (needs further testing when the Phantom Wolves arrive). Interestingly this doesn’t seem to be active on any skill or item relating to Lyn’s Doubles. |
| 4294967296 | RangeReliance | This flag is set on Corrin’s Quality Time. Unit gains supports points with allies that are within range set by `RangeI` & `RangeO`. |
| 8589934592 | PickupReliance | This flag is set on Byleth’s Lost and Found. Basically contains the functioning of the skill. If Lost & Found is edited to activate all the time, who the skill holder gains support points with seems to be RNG that is generated at the start of the chapter/skirmish. Resetting the chapter resets this specific set of RNG? |
| 17179869184 | MoveCostFree | This flag is set on Sigurd’s Covert type Gallop. It ignores all standard terrain movement costs (though will need a bit more research to double check if it affects otherwise impassable terrain). |
| 34359738368 | MoveEnemyPass | This flag is set on the Thief’s Pass, and like its namesake allows a unit to pass through enemies. |
| 68719476736 | ResetDisorder | This flag is set on Tiki’s Lifesphere and Qi Adept type Divine Blessing, as a means to reset negative status effects. Bizarrely it’s not used in Micaiah’s Qi Adept type Great Sacrifice… |
| 137438953472 | ItemHealAround | This flag is set on Citrinne’s Generosity. Needs more research, but appears to give the effect of a healing item to surrounding units (as defined by the `RangeI` & `RangeO` parameters).|
| 274877906944 | ItemHealGive | This flag is set on Etie’s Energized. Needs more research, but appears to to trigger the skill’s effect (though Energized uses a `GiveSids` parameter specifically) after using a healing item.<br><br>If this skill is the start of a "skill bloodline" and a skill with the Reactable flag enabled is in `GiveSids`, it won't work unless you're beside Alear. When you're beside Alear & it activates, it can constantly give you an extra action until your HP becomes full & items that heal HP can no longer be used.<br><br>You can get it to function like expected, [with something like this.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ItemHealGive-Flag-Data-Block)<br><br>Doesn't follow other skill with `Priority`. If for example, skill with this `Flag` give the same speed buffs as Speedtaker, & unit already has Speedtaker buff, it will not grant the next speed buff down when `Flag` activates. |
| 549755813888 | SelfHealRod | This flag is set on the High Priest’s Self-Healing, and likely enables staff users to target themselves with healing staves. |
| 1099511627776 | OnlyRecvoerRod | This flag is set on Hortensia’s Big Personality. While the description says it only affects healing staves, it affects all staves except Rescue. Grants +1 vision bonus when Illume is used. [Source of Illume info.](https://fireemblemwiki.org/wiki/Big_Personality) |
| 2199023255552 | DecayEnhance | This flag is set on skill effects that have a decaying stat boost or penalty that is reduced by 1 each turn if [`Cycle`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle) is 2 or 3, if it's not, then it will reduce by 1 on it's last [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) if [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) is more than 1, which is fully gone when [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) is 0.<br><br>Flag is used in the effect of Pure Water, Seal X skills, & Draconic Hex. |
| 4398046511104 | SubEngageCountLimit | This flag is set on the Divine Dragon’s Divine Spirit, and appears to have the same effect as the Deep Synergy bonus from Bond 20 with Emblems - that is, reducing the maximum engage meter count by 1. |
| 8796093022208 | ReverseCount | This flag is set on Timerra’s Racket of Solm. Its actual function is unknown and needs more research. |
| 17592186044416 | ReCooking | This flag is set on Bunet’s Seconds?. Needs more research, but appears to trigger specifically after eating a Meal. |
| 35184372088832 | BasisSkill | Skill’s modifiers to HP, Str, Mag, Dex, Spd, Def, Res, Lck, Bld, Mov, Hit, Crit, Avoid, Dodge do not apply a blue/red color on the stat and do not display as an effect granted by a Skill. (Used on the -10 Hit/Avoid and -20 Hit/Avoid Skills granted to enemies on Normal Mode)<br><br>BasisSkill Flag only works with skills gained during chapters/skirmishes or if it's set in a Person.xml's _`Sids`. Will not work if only EnhanceLevel is affected. |
| 70368744177664 | Unstoppable | Used for many skills but unknown what it actually does; the status effect skills (three poisons, silence, freeze, 'weaken', broken, 'enhanced'), null damage, Sombron's barrier effect to reduce damage, Perceptive, Covert Divine Speed poison effect, & the Decoy flag. |
| 140737488355328 | HideChangeGod | Used on Eirika and Ephraim’s Night and Day. |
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
```
			<Param Out="" Sid="SID_スマッシュ" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="3" Target="0" Frequency="0" Stand="1" Action="0" Condition="" ActNames="吹き飛ばし率;吹き飛ばし距離;" ActOperations="=;+;" ActValues="100;1;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_最後の攻撃;" RemoveSids="" SyncConditions="" SyncSids="SID_追撃不可;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_最後の攻撃" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="3" Target="0" Frequency="0" Stand="1" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="4194369" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

###### ItemHealGive Flag Data Block
Originally made by `Erin Rose`, then edited.
When unit recovers HP using an item, grants another action only once per phase. Also grants Str+2, Build+2, Crit+5 for 2 turn.

```
			<Param Out="" Sid="SID_筋肉増強剤" Name="MSID_PrivateSkill_Atie" Help="MSID_H_PrivateSkill_Atie" CommandName="MSID_PrivateSkill_Atie" CommandHelp="MSID_H_PrivateSkill_Atie" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="筋肉増強剤" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="20" Target="0" Frequency="0" Stand="0" Action="0" Condition="スキル所持( &quot;AtieSecondTurnBurnout&quot; ) == 0" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_AtieEatingTime;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="16384" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_AtieEatingTime" Name="MSID_PrivateSkill_Atie" Help="MSID_H_PrivateSkill_Atie" CommandName="MSID_PrivateSkill_Atie" CommandHelp="MSID_H_PrivateSkill_Atie" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="筋肉増強剤" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_AtieSecondTurn;SID_AtieSecondTurnBurnout;SID_筋肉増強剤_効果;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="274877923328" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_AtieSecondTurn" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="筋肉増強剤" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="4" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="16777217" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_AtieSecondTurnBurnout" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="筋肉増強剤" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="3" Life="1" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_筋肉増強剤_効果" Name="MSID_PrivateSkill_Atie" Help="MSID_H_PrivateSkill_Atie" CommandName="MSID_PrivateSkill_Atie" CommandHelp="MSID_H_PrivateSkill_Atie" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="筋肉増強剤" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="2" Life="2" Timing="3" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="必殺値;" ActOperations="+;" ActValues="5;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="2" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="2" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
```

</details>

### Efficacy
<details>
<summary>Click</summary>

Grants effectiveness to a certain enemy type. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.
</details>

### BadIgnore
<details>
<summary>Click</summary>

Grants immunity to this value of `BadState`.

</details>

### BadState
<details>
<summary>Click</summary>

This value sets status conditions if the skill is present on a unit. Some for sure & maybe all `BadState`s can be combined together?

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Needs testing. Likely does nothing. |
| 1 | Poison | Poison effect. Adds an additional point of damage to DMG result if the inflicted unit takes additional DMG. Comes with [skull with 1 x `IconBmap`.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/) |
| 2 | SeverePoison | Poison effect - two stacks. Adds two additional points of damage to DMG result if the inflicted unit takes additional DMG. Comes with [skull with 3 x's `IconBmap`.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/) |
| 4 | DeadlyPoison | Poison effect - three stacks. Adds three additional points of damage to DMG result if the inflicted unit takes additional DMG. Comes with [skull with 5 x's `IconBmap`.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/) |
| 7 | PoisonMask | **Needs testing.** Is the combination of all three poison flags? (1+2+4) |
| 8 | Heal | **Needs testing.** Used on Unyielding skills and Renewal. Triggers auto healing/start of turn recovery. |
| 16 | Sleep | **Needs testing.** When unit is inflicted, unit will have their action removed start of turn, but can be refreshed through Dances? Also, while unit's oBody model will get its color back, unit cannot fight back in opposite phase? |
| 32 | Silence | Silence effect. Stops unit from using tomes or staves. |
| 64 | Charm | **Needs testing.** Unused in version 2.0.0. When unit is inflicted, unit tries to move toward allies & fight them? When 2 or more allies are inflicted, they will move towards & try to battle each other? |
| 128 | Confusion | **Needs testing.** Causes units on the same team to attack other units on the same team.<br><br>If unit is confused &/or charmed and is constantly synced to a skill with Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag), unit has action cap in Enemy Phase. What is the action cap? If more than one unit is synced with Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag), a unit will act, then the other unit with act. |
| 256 | Freeze | Freeze effect. Stops unit from moving. Disable's skills with `Removable` values higher than 0, like Canter. |
| 512 | Weakness | **Needs testing.** Allows items with Item.xml [`UseType="18"` &/or `AddType="18"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#itemdata) to get rid of skill. Enables a small red arrow that is placed in the bottom right of the tile the unit's map model is on. Usually used in skills with their [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) as negative integers. |
| 1024 | Stun | Break effect. Stops unit from counter attacking.<br><br>When unit has this Flag in their `BadIgnore`, unit can still be selected by foe's Fracture staff but is still immune from Break.<br><br>Weapon triangle induced breaks only last for one battle while skill induced breaks can last longer.<br><br>You're able to edit the game so that players are broken in player phase & enemies are broken in enemy phase. This will cause some issues, such as...<br><br>If the user used Call Doubles & initates attack, the doubles will deal damage, but it will only show in the battle forecast before you fight the enemy.<br><br>You're able to attack but you won't deal damage & will experience many animation issues. Such as T posing, camera zooms, model freezes, etc.<br><br>You can sync to skills that affect each [`RangeTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#RangeTarget) that have their `RangeI="255"` to disable the Attack command for all teams. When this is set enemy & ally team won't act & move.<br><br>The beginning of All for One's animation will play without the attacker having a weapon, then fade to black. These issues require you to skip the animation to proceed. Only Micaiah's, Byleth's, Tiki's Engage Attack animation will run properly. With Combat Animations on, the Engage Link between Emblem Edelgard & Byleth softlock the game. To remedy this, you can disable Engage Attacks from showing up in the Command Menu by having their skill `Condition`s check if unit isn't broken, skill is able to be selected.<br><br>You won't be able to Chain Guard, Bonded Shield, Dance or Contract.<br><br>When enemies are broken going into enemy phase with break still active, the UI will act as if break status has been removed when it has not.<br><br>If edited, can be inflicted even if unit misses.<br><br>Status can be cleared with items with [`UseType="18"` &/or `AddType="18"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#itemdata)<br><br>If there's stuff missing regarding this topic, click [here](https://discord.com/channels/1081322520516493384/1261795133230153728/1372741460776194230). |
| 2048 | Interact | Is used in a skill given to all Armored Units in Job.xml. Likely disables weapon triangle breaks but not skill breaks. Can't be used as a `BadState`? |
| 4096 | Decoy | Sets the skill target as a decoy, enemies will focus the afflicted unit during the next phase. Even in Maddening mode where enemies won't attack a unit they deal 0 damage to or have 0 hit against, they will attack! Used in Soren’s Assign Decoy. |
| 8192 | NotEnhance | Removes buffs to [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) & Enhance blue arrow from showing up. |
| 65536 | Enhance | Might be purely visual? Enables a small blue arrow that is placed in the bottom right of the tile the unit's map model is on. Usually used in skills with their [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) as positive integers. |
| 131072 | Immovable | Grants the unit immunity to skills that would otherwise move the skill holder. This includes the Smash effect. If unit is Immovable, unit can't `MoveSelf`, if Target is Immovable, unit can't `MoveTarget`. Unit cannot selected by foe's Entrap staves. Allies can't use Rescue, Warp or Rewarp unit, but unit can Rewarp themselves. Used in Anchor. |
| 262144 | NotMove | Like Freeze, but there's some differences. There's no icon, it can't be Restored, or be removed by Headlong Rush. |
| 524288 | NotWeaponWeight | Sets all weapon weight to 0. |
| 1048576 | NotChainAttacked | Foes can't chain attack. Is there a difference between this & giving foe a skill with `Timing="5" GiveTarget="2" RangeI="1" RangeO="99"` that gives their chain attacking allies `Timing="7" ActNames="攻撃回数;" ActOperations="=;" ActValues="0;"` with the EnableChaining [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag)? |
| -2147483648 | IgnoreDebug | Does nothing on its own? Is it like HauntChainAttack where other `Flag`s needs to be set to see effect in game? |

</details>

### WeaponProhibit
<details>
<summary>Click</summary>

Prohibits the use of certain weapon types for the skill. Commonly used to limit weapons for Engage Attacks. Values can be combined.

| Value | Weapon |
|-------|--------|
|1 | None |
|2| Sword |
|4| Lance |
|8| Axe |
|16| Bow |
|32| Dagger |
|64| Tome |
|128| Staff |
|256| Arts |
|512| Special (e.g. Cannonballs, Dragonstones, Tiki's weapons, enemy Dragon Breaths) |

Add the relevant weapon flags to disable; the 1 / None flag is also added in any restriction of weapon types.

</details>

### Stat Enhancements
<details>
<summary>Click</summary>

Increases or decreases the value of stats. In the base game this increase is limited to 20 from all sources, but the value can be any integer between -40 to 40. A number like -21 can remove a +20 boost, -1 more of the same stat.

`EnhanceLevel` increases the effective level of the unit. Used in Roy's Rise Up skill. `EnhanceLevel` can't be a negative integer, despite it's `Min="-40"`.

Doesn't need to have [`Timing="1"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) Ignores `Condition`?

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

</details>

### Weapon Level Buffs
<details>
<summary>Click</summary>

Increases the weapon level of `Weapon`. This can allow units to use weapons they can't wield due to their class weapon restrictions & class weapon ranks. Used in Micaiah's Cleric skill. Any integer above 1 will only work if skill is 1st generation, cannot be given or synced to.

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
| WeaponLevel.Rod | Used exclusively in Micaiah’s 3 Cleric skills. Lets unit use staves. |
| WeaponLevel.Fist | Unused. Lets unit wield arts. |
| WeaponLevel.Special | Unused. Lets unit wield weapons like Cannonballs, Dragonstones, Tiki's weapons, enemy Dragon Breaths, etc. |

If a Item.xml `WeaponLevel` is edited to be higher than a Job.xml `MaxWeaponLevel.`Weapon, it causes units to have those weapons unequipped before the chapter/skirmish starts. They won't be able to equip them, basically becoming statues.

<img alt="No Skill - Help Foes ReEquip Weapons" src="https://github.com/user-attachments/assets/325acb7d-30ac-4cc1-8807-e49c90bad192" />

The most clean way to fix this issue with just XML edits is to have a skill set for all Job.xml `Style`s, `Skills`, excluding None Style, which can be connected through a dummy skill. This skill must have lower `Priority` skill that sets all WeaponLevel to 5 that has its `SyncConditions="ターン == 0 || 軍 == １軍;"`, syncing to a dummy skill with higher `Priority`. For reasons wexiyeb618 doesn't know [`Cycle="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki) won't work so we use `ターン == 0` & everyone needs to have these `SID`s 

We'll use a dummy parent skill to insert into Job.xml since it's an easy way for you to test your skills in general & if you ever decide that there's certain skills you want everyone to have, you can just sync them to the dummy parent `SID` in Job.xml.

Job.xml

```
			<Param Out="" Style="スタイル無し" Name="MBSID_None" Help="MBSID_H_None" Skills="SID_SkillsForAll;" />
			<Param Out="" Style="連携スタイル" Name="MBSID_Cooperation" Help="MBSID_H_Cooperation" Skills="SID_チェインアタック許可;SID_SkillsForAll;" />
			<Param Out="" Style="騎馬スタイル" Name="MBSID_Horse" Help="MBSID_H_Horse" Skills="SID_SkillsForAll;" />
			<Param Out="" Style="隠密スタイル" Name="MBSID_Covert" Help="MBSID_H_Covert" Skills="SID_地形回避有利時２倍;SID_SkillsForAll;" />
			<Param Out="" Style="重装スタイル" Name="MBSID_Heavy" Help="MBSID_H_Heavy" Skills="SID_相性ブレイク無効;SID_SkillsForAll;" />
			<Param Out="" Style="飛行スタイル" Name="MBSID_Fly" Help="MBSID_H_Fly" Skills="SID_SkillsForAll;" />
			<Param Out="" Style="魔法スタイル" Name="MBSID_Magic" Help="MBSID_H_Magic" Skills="SID_相手の地形回避有利時０;SID_SkillsForAll;" />
			<Param Out="" Style="気功スタイル" Name="MBSID_Prana" Help="MBSID_H_Prana" Skills="SID_チェインガード許可;SID_SkillsForAll;" />
			<Param Out="" Style="竜族スタイル" Name="MBSID_Dragon" Help="MBSID_H_Dragon" Skills="SID_SkillsForAll;" />
```

Skill.xml

```
			<Param Out="" Sid="SID_SkillsForAll" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_AllWeaponLevels_Max_NotForPlayers_1;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_AllWeaponLevels_Max_NotForPlayers_1" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="ターン == 0 || 軍 == １軍;" SyncSids="SID_AllWeaponLevels_Max_NotForPlayers_2;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="5" WeaponLevel.Sword="5" WeaponLevel.Lance="5" WeaponLevel.Axe="5" WeaponLevel.Bow="5" WeaponLevel.Dagger="5" WeaponLevel.Magic="5" WeaponLevel.Rod="5" WeaponLevel.Fist="5" WeaponLevel.Special="5" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_AllWeaponLevels_Max_NotForPlayers_2" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

Units will now reequip their weapons.

<img alt="With Skill - Help Foes ReEquip Weapons" src="https://github.com/user-attachments/assets/fb3d7b09-c6c0-4d62-b2e8-8be6e7a987e8" />

There's still issues with this skill.

<img alt="ReEquip Skill - Problem 1" src="https://github.com/user-attachments/assets/6e01cb69-f8b6-4c32-93fb-95016d587a04" />

For units not selected, they're able to equip weapons they normally can't by putting in their inventory then Trading.

<img alt="ReEquip Skill - Problem 2" src="https://github.com/user-attachments/assets/7b8d2386-5d4f-4fe0-9221-57f2c9212315" />

With the weapon greyed out, if you even switch to a different weapon outisde of [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) 21-22 skills that change `EquipIids`, you won't be able to attack with the weapon (unless you get an `SID` that allows you again.)

However, if you leave it, you can still enemy phase with it.

<img alt="ReEquip Skill - Problem 3" src="https://github.com/user-attachments/assets/bcedfca7-c568-4bfa-abbe-8cf2af154828" />

You can do the same thing with weapons unit can't normally use if for example, you have a skill that allows unit to wield all weapons if their engaged with Leif.

Here's what happens when a flying unit performs their critical animation with arts equipped:

<img alt="ReEquip Skill - Problem 4" src="https://github.com/user-attachments/assets/fc266569-e55c-4977-83ae-0596168d5fcf" />
</details>

### Effect
<details>
<summary>Click</summary>

[String] The effect that is displayed when the skill is active during a battle. Controls visual/sound effects for the skill, which can play on skill activation, shoot and hit. These are controlled in effect.xml, which you can modify to create your own ‘custom’ (to an extent) effects. General, Synchro & Engage effects differences unknown. While many Effects are unused in Skill.xml, they can all be used in it. They likely can't be used with all [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s. Can also be used in [Chapter scripts.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)

Table of existing skill effects from Effect.xml (Translations are from [DeepL.)](https://www.deepl.com/en/translator)

[Linked](https://vimeo.com/1115247180) is a video showcasing some of these `Effect`s outside of combat. Video made using entries from
[Test Skill Effects.zip](https://github.com/user-attachments/files/23143375/Test.Skill.Effects.zip). Zip is incomplete, you'll have to add/match the entries to a proper Job.xml & Skill.xml.

:white_check_mark: = Effect can be played, :x: = Effect can't be played

| JP Sequence Name | English Translation | Effect Description | [Timing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s |
|------------------|---------------------|--------------------| ---------------------------------------------------------------------------------- |
| エフェクト無し | No effect | Sometimes even if your skill contains the Invisible flag, you'll still see an orange effect & hear the pop up sound. This disables that completely. Also having the `Effect` be just blank seems to do the same thing. | Doesn't play effect likely for all `Timing`s. |
| 汎用スキル | General Skill | Used in most skills. | :white_check_mark:<br>:x: 24 |
| 汎用ヒットスキル | General Hit Skill | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180) | :white_check_mark: 24<br>:x: |
| シンクロスキル | Synchronization Skill | Used for Emblem sync skills. | :white_check_mark:<br>:x: 24 |
| エンゲージスキル | Engage Skill | Used in skills active when engaged with Emblems. | :white_check_mark:<br>:x: 24 |
| 毒ヒットスキル | Poison Hit Skill | Used in `SID_毒`, `SID_猛毒` & `SID_沈黙`. These skills are found weapons & skills that gives foes poison, a.k.a. in Item.xml `GiveSids`. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=2s) | :white_check_mark: 10-12, 18, 24<br>:x: |
| 汎用ステータス上昇 | General Status Increase | Used in Instruct, Rally Spectrum & Assign Decoy. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=7s) | :white_check_mark: 22, 24<br>:x: |
| 汎用ステータス下降 | General Status Decrease | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=11s). | :white_check_mark: 24<br>:x: |
| 汎用回復スキル | General Recovery Skill | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=14s) | :white_check_mark: 24<br>:x: |
| 汎用スキル_発動ヒット | General Skill Activation Hit | Used in Poison Strike & Savage Blow. | :white_check_mark: 18, 24<br>:x: |
| 汎用スキル_発動ステータス下降 | General Skill Activation Status Decrease | Used in Seal Skills, Spirit Strike, Flickering Flower & other. Seemingly with any [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s from 2-15 & with combat animations on, the game transitions to the animation camera, but models won't appear. You cannot skip to proceed, so you're softlocked! | :white_check_mark: 18, 24<br>:x: Likely all of 2-15, with Combat Animations ON |
| 汎用スキル_発動ステータス上昇 | General Skill Activation Status Increase | Unused in Skill.xml & Chapter scripts. | :white_check_mark: 24<br>:x: |
| シンクロスキル_発動ヒット | Synchro Skill Activation Hit | Unused in Skill.xml & Chapter scripts. | :white_check_mark: 24<br>:x: |
| シンクロスキル_発動ステータス下降 | Synchro Skill Activation Status Decrease | Used in Draconic Hex. Seemingly with any [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s from 2-15 & with combat animations on, the game transitions to the animation camera, but models won't appear. You cannot skip to proceed, so you're softlocked! | :white_check_mark: 18, 24<br>:x: Likely all of 2-15, with Combat Animations ON |
| シンクロスキル_発動ステータス上昇 | Synchro Skill Activation Status Increase | Used in Shield Gambit. | :white_check_mark: 24<br>:x: |
| エンゲージスキル_発動ヒット | Engage Skill Activation Hit | Used in Attuned. | :white_check_mark: 18, 24<br>:x: |
| エンゲージスキル_発動ステータス下降 | Engage Skill Activation Status Decrease | Used in Torrential Roar, for the stat nerf. | :white_check_mark: 24<br>:x: |
| エンゲージスキル_発動ステータス上昇 | Engage Skill Activation Status Increase | Unused in Skill.xml & Chapter scripts. | :white_check_mark: 24<br>:x: |
| 魔砲台無 | Magic Cannon Turret | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=18s) | :white_check_mark: 24<br>:x: |
| 魔砲台炎 | Magic Cannon Flame | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=22s) | :white_check_mark: 24<br>:x: |
| 魔砲台雷 | Magic Cannon Thunder | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=25s) | :white_check_mark: 24<br>:x: |
| 魔砲台風 | Magic Cannon Typhoon | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=28s) | :white_check_mark: 24<br>:x: |
| 魔砲台闇 | Magic Cannon Dark | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=32s) | :white_check_mark: 24<br>:x: |
| 魔砲台光 | Magic Cannon Light | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=35s) | :white_check_mark: 24<br>:x: |
| 火炎砲台 | Flame Cannon | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m018.txt.bundle` There are skills with the same name, with two others chapter specific versions. One for Chapter 19 & one for Paralogue 13. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=39s) | :white_check_mark: 24<br>:x: |
| 弓砲台 | Archery Battery | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m008.txt.bundle` There's a skill with the same name, with another version used specifically for Paralogue 10. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=45s) | :white_check_mark: 24<br>:x: |
| 全弾発射 | Full salvo | Unused in Skill.xml & Chapter scripts. However there are skills with similar names. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=50s) | :white_check_mark: 24<br>:x: |
| 汎用エンゲージ技 | General Engage Technique | Used in Engage Attacks, but not all. This `Effect` and other Engage Technique `Effect`s plays same `Effect` as General Hit Skill outside of combat. | :white_check_mark: 24<br>:x: |
| エンゲージ技_シグルド | Engage Technique Sigurd | Used in Override. | :white_check_mark: 24<br>:x: |
| エンゲージ技_ロイ | Engage Technique Roy | Used in Blazing Lion. | :white_check_mark: 24<br>:x: |
| エンゲージ技_ミカヤ | Engage Technique Micaiah | Used in Great Sacrifice. | :white_check_mark: 24<br>:x: |
| エンゲージ技_アイク | Engage Technique Ike | Used in Great Aether. | :white_check_mark: 24<br>:x: |
| エンゲージ技_カムイ | Engage Technique Kamui (Corrin) | Used in Torrential Roar, for the command. | :white_check_mark: 24<br>:x: |
| エンゲージ技_ベレト | Engage Technique Beret (Byleth) | Used in Goddess Dance. | :white_check_mark: 24<br>:x: |
| エンゲージ技_G1 | Engage Technique G1 | Used in Divine Blessing. | :white_check_mark: 24<br>:x: |
| エンゲージ技_G4a | Engage Technique G4a | Used in Cataclysm. | :white_check_mark: 24<br>:x: |
| エンゲージ技_G4b | Engage Technique G4b | Used in Cataclysm, Dragon class type version. | :white_check_mark: 24<br>:x: |
| エンゲージ技_G6 | Engage Technique G6 | Used in Giga Levin Sword. | :white_check_mark: 24<br>:x: |
| エンゲージ技_G5 | Engage Technique G5 | Used in Dark Inferno. | :white_check_mark: 24<br>:x: |
| エンゲージ技_G0 | Engage Technique G0 | Used in Houses Unite. | :white_check_mark: 24<br>:x: |
| 火山弾 | Volcanic Bomb | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g004.txt.bundle` & `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m023.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=56s) | :white_check_mark: 24<br>:x: |
| 雪崩 | Avalanche | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m024.txt.bundle` | :white_check_mark:<br>:x: 24 |
| エンゲージビーム | Engage Beam | Unused in Skill.xml? but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m025.txt.bundle` | :white_check_mark:<br>:x: 24 |
| 大柱バリア | Great Pillar Barrier | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m025.txt.bundle` | :white_check_mark:<br>:x: 24 |
| ソンブルバリア_Lv4 | Sombron Barrier Lv4 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m42s) | :white_check_mark: 24<br>:x: |
| ソンブルバリア_Lv3 | Sombron Barrier Lv3 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m40s) | :white_check_mark: 24<br>:x: |
| ソンブルバリア_Lv2 | Sombron Barrier Lv2 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m37s) | :white_check_mark: 24<br>:x: |
| ソンブルバリア_Lv1 | Sombron Barrier Lv1 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m35s) | :white_check_mark: 24<br>:x: |
| ソンブルバリア_破壊 | Sombron Barrier Destroy | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m2s) | :white_check_mark: 24<br>:x: |
| ソンブル_消滅 | Sombron Annihilation | Unused in Skill.xml & Chapter scripts. | :white_check_mark:<br>:x: 24 |
| 魔法陣 | Magic Circle | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g001.txt.bundle` & `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m8s) | :white_check_mark: 24<br>:x: |
| 闇紋章士_召喚 | Dark Herald Summon | Unused in Skill.xml & Chapter scripts. | :white_check_mark:<br>:x: 24 |
| 闇紋章士_消滅 | Dark Herald Annihilation | Unused in Skill.xml & Chapter scripts. | :white_check_mark:<br>:x: 24 |
| 連動破壊 | Chain Reaction | Unused in Skill.xml & Chapter scripts. | :white_check_mark:<br>:x: 24 |
| 水晶破壊 | Crystal Destruction | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g006.txt.bundle`? & `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\s006.txt.bundle` | :white_check_mark:<br>:x: 24 |
| カムイ竜脈 | Kamui Dragon Vein | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\s007.txt.bundle` Name is like the `OverlapRange`s of Dragon Vein. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m11s) | :white_check_mark: 24<br>:x: |
| 橋起動 | Bridge Activation | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\s009.txt.bundle` | :white_check_mark:<br>:x: 24 |
| 橋が落ちる | The bridge collapses | Unused in Skill.xml & Chapter scripts. | :white_check_mark:<br>:x: 24 |
| ワープ演出 | Warp effect | Unused in Skill.xml & Chapter scripts. | :white_check_mark:<br>:x: 24 |
| ドロップアイテム | Drop Item | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g001.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m17s) | :white_check_mark: 24<br>:x: |
| 魔法陣_G001 | Magic circle G001 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g001.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m19s) | :white_check_mark: 24<br>:x: |
| 火山弾_G004 | Volcanic Bomb G004 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g004.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m22s) | :white_check_mark: 24<br>:x: |
| 水球 | Water Polo | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m28s) | :white_check_mark: 24<br>:x: |
| 起動盤 | Startup disk | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g003.txt.bundle` <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=1m32s) | :white_check_mark: 24<br>:x: |

With just XML edits, if you're trying to get Hit Effects to play when you hit others but only when your skill procs, see example below.

```
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_1" Name="MSID_PrivateSkill_TharjaAwakening" Help="MSID_H_PrivateSkill_TharjaAwakening" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_1;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="39" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_2" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_2;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_3" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="3" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_3;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_4" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="4" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_4;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_5" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="5" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_5;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_6" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="6" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_6;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_7" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="7" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_7;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_8" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="8" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_8;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_PrivateSkill_TharjaAwakening_9" Name="MSID_PrivateSkill_TharjaAwakening" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="執着" IconBmap="" Priority="9" Layer="0" Order="0" Cycle="0" Life="0" Timing="8" Target="0" Frequency="0" Stand="0" Action="1" Condition="スキル確率( 技 * 2) &amp;&amp; (MaxHP - HP) &gt; 0" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_9;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0"/>
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_1" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_1;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_1" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_2;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_2" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_2;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_2" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_3;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_3" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_3;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_3" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_4;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_4" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_4;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_4" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_5;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_5" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_5;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_5" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_6;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_6" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_6;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_6" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_7;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_7" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_7;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_7" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_8;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_8" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_8;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_8" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="12" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_PrivateSkill_TharjaAwakening_9;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_9" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="11" Target="0" Frequency="0" Stand="0" Action="2" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="毒ヒットスキル" InheritanceCost="0" InheritanceSort="0" />
```

Since it's just XML edits, we are forced to have have these many `SID`s, because...

You're not able to `RemoveSIDs` during battle, but we can set `Action` above 0 to `GiveSids` to others.

`SID`s given in battle are permanent just for the battle, if [`Cycle="0"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle) so we use `Priority` 1-50 to nullify skills.

`SID_Remove_IfFoeHit...` & `SID_IfFoeHit...` are in their own `Priority` 1-50 chains because you can only give others 1 SID in a `Priority` 1-50 chain during battle.

Units are able to perform a maximum of 9 atttacks in vanilla by using Loderstar Rush while in the Dragon class type.

Unique sets consisting 3 `SID`s are required for each attack, -1 for the last attack. 3*9-1=26.

A proc skill which gives other unit poison hit effect.<br>
A skill that plays the poison hit effect while hit while giving self the `SID` that overrides the poison hit effect skill.<br>
A skill that gives foe the proc skill again but with higher `Priority` in the 1-50 range so the proc doesn't stack with itself & to restart the chain.

</details>

# Miscellaneous
<details>
<summary>Click</summary>

Various resources for aspects of the skills file. In most cases meant to only be refreshers, not to teach you to understand their full use.

</details>

## Skill Commands

<details>
<summary>Click</summary>

Skill Commands are the basis of skill modification. In simple terms, most, but not all, of these can be put into `Condition`, `GiveCondition`, `SyncConditions` `ActNames` & `ActValues`. This data primarily comes from `triabolical`, so thanks to them for compiling this data. For more detail, check out the [Engage Skill Commands Google Sheet](https://docs.google.com/spreadsheets/d/10csLzRQrtT3fhB7hSSR7oQRxzUdnLFi9LQOj_08lJlQ/edit?gid=0#gid=0).

You can't always copy & paste command names & expect them to work, you should search them in Skill.xml to see how they're written. Not all of these Skill Commands are used but they may be used in other people's edited Skill.xmls so search those too.

There are more skill commands [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

When a skill command uses `(&quot;Portion_Of_String&quot;)` it will look for whatever ID has that portion of string, it doesn't matter if in it's in the middle of the string. An [example](https://youtu.be/CfZ6_O7IE9Q) of this ingame is Chrom allowing Alfred to chain attack twice when the skill was intended to just activate for Robin.

Many of the below commads can have `相手の` as a prefix. `相手の` basically means other, which could be Ally or Foe or both depending on rest of skill.

:white_check_mark: = Skill Command can be used, :x: = Skill Command can't be used

| Class Name                       | Name(s)     | [Timing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s | Notes |
|----------------------------------|-------------|------------------------------------------------------------------------------------|-------| 
| MoveDistanceCommand              | 移動距離        | :white_check_mark: 3, 7<br>:x: | Used exclusively in Momentum[+]. Checks how many tiles unit has moved. |
| MoveCostCommand                  | 移動コスト   | :white_check_mark: 2<br>:x: | Used exclusively in Air Raid. Checks for movement cost.  |
| MoveTypeCommand                  | 移動タイプ       | :white_check_mark: 2<br>:x: | Used exclusively in Air Raid. Checks for unit move type, like flying, cavalry, infantry. |
| PosXCommand                      | X           | :white_check_mark: 2<br>:x: | X on its own represents all tiles in the X axis. |
| PosZCommand                      | Z           | :white_check_mark: 2<br>:x: | Z on its own represents all tiles in the Y axis. |
| PosLowXCommand                   | x           | :white_check_mark:<br>:x: | What's the difference between this & non low version? |
| PosLowZCommand                   | z           | :white_check_mark:<br>:x: | What's the difference between this & non low version? |
| ForceCommand                     | 軍           | :white_check_mark: 0, 3, 15<br>:x: | Checks what team units are in. |
| Force1stCommand                  | １軍          | :white_check_mark: 0, 3, 15<br>:x: | Player team. |
| Force2ndCommand                  | ２軍          | :white_check_mark: 0<br>:x: | Enemy team. |
| Force3rdCommand                  | ３軍          | :white_check_mark:<br>:x: | Ally team but also could mean additional yellow enemy team, as seen in Fell Xenologue 4. |
| MapPhaseCommand                  | フェイズ       | :white_check_mark:<br>:x: |
| PhaseCurrentCommand              | 自軍          | :white_check_mark:<br>:x: |
| PhaseOtherCommand                | 他軍          | :white_check_mark:<br>:x: |
| GenderCommand                    | 性別          | :white_check_mark: 3, 20<br>:x: |
| GenderMaleCommand                | 男性          | :white_check_mark: 3, 20<br>:x: |
| GenderFemaleCommand              | 女性          | :white_check_mark: 3, 20<br>:x: |
| UnitIdentCommand                 | 識別子         | :white_check_mark: 20<br>:x: | Used exclusively in Knightly Escort. |
| LevelCommand                     | レベル         | :white_check_mark: 3, 5 <br>:x: |
| InternalLevelCommand             | 内部レベル     | :white_check_mark:<br>:x: |
| JobInternalLevelCommand          | 兵種の内部レベル | :white_check_mark:<br>:x: |
| TotalLevelCommand                | 総レベル        | :white_check_mark:<br>:x: |
| GodLevelCommand                  | 神将レベル       | :white_check_mark: 20<br>:x: |
| GodGoodWeaponCommand             | 紋章士の得意武器  | :white_check_mark: 8<br>:x: |
| GodEngagingCommand               | エンゲージ中      | :white_check_mark: 0, 8, 12, 21, 27<br>:x: |
| EngageCountCommand               | エンゲージカウント   | :white_check_mark: 18, 27<br>:x: | Affects & checks for charges for Engage Meter. |
| EngageCountLimitCommand          | エンゲージカウント限界 | :white_check_mark: 18, 27<br>:x: | Checks for maximum amount of charges Engage Meter can hold. |
| ExpCommand                       | 経験値         | :white_check_mark:<br>:x: |
| RodExpCommand                    | 杖経験値        | :white_check_mark:<br>:x: |
| GainExpCommand                   | 取得経験        | :white_check_mark: 17<br>:x: |
| ExpBattleGiveCountCommand        | 与戦闘経験累積数    | :white_check_mark:<br>:x: |
| ExpDestroyCountCommand           | 撃破経験累積数     | :white_check_mark:<br>:x: |
| ExpRodCountCommand               | 杖経験取累積数     | :white_check_mark:<br>:x: |
| ExpInterferenceCountCommand      | 妨害杖経験累積数    | :white_check_mark:<br>:x: | Affects all staves labeled as Offensive staves [here?](https://fireemblemwiki.org/wiki/Staff#Offensive_staves) |
| ExpDanceCountCommand             | 踊り経験累積数     | :white_check_mark:<br>:x: |
| GainGoldCommand                  | 取得ゴールド      | :white_check_mark:<br>:x: |
| ItemIndexCommand                 | アイテム        | :white_check_mark:<br>:x: |
| DropItemRatioCommand             | アイテム落下率     | :white_check_mark:<br>:x: |
| PickupItemCommand                | 拾得アイテム      | :white_check_mark: 16-17<br>:x: | Lets unit obtain item in quotes. |
| HPCommand                        | HP          | :white_check_mark: 0-1, 3-5, 9, 12, 18, 24-27<br>:x: | While HP can be changed to 0 in many [`Timing`s,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing), unit will not dissappear until after combat or staff use. |
| MaxHPCommand                     | MaxHP       | :white_check_mark: 0-1, 3-5, 12, 18, 24-27<br>:x: |
| StrCommand                       | 力           | :white_check_mark: 2-3, 7-8, 10, 18<br>:x: |
| TechCommand                      | 技           | :white_check_mark: 2-3, 6, 8-9, 12<br>:x: | Dexterity. |
| QuickCommand                     | 速さ          | :white_check_mark: 2-3, 5, 11<br>:x: | Speed. |
| LuukCommand                      | 幸運          | :white_check_mark: 0, 2-3, 8-11, 17, 26<br>:x: |
| DefCommand                       | 守備          | :white_check_mark: 2-3, 8<br>:x: | Doesn't consider TerrainDefense? |
| MagicCommand                     | 魔力          | :white_check_mark: 2-3, 7, 8, 10, 18<br>:x: |
| MdefCommand                      | 魔防          | :white_check_mark: 2-3<br>:x: | Resistance. Doesn't consider TerrainDefense? |
| PhysCommand                      | 体格          | :white_check_mark: 3-7, 22<br>:x: | Build. |
| LinkStrCommand                   | 連動の力        | :white_check_mark:<br>:x: |
| LinkTechCommand                  | 連動の技        | :white_check_mark:<br>:x: |
| LinkQuickCommand                 | 連動の速さ       | :white_check_mark:<br>:x: |
| LinkLuukCommand                  | 連動の幸運       | :white_check_mark:<br>:x: |
| LinkDefCommand                   | 連動の守備       | :white_check_mark:<br>:x: |
| LinkMagicCommand                 | 連動の魔力       | :white_check_mark:<br>:x: |
| LinkMdefCommand                  | 連動の魔防       | :white_check_mark:<br>:x: |
| LinkPhysCommand                  | 連動の体格       | :white_check_mark:<br>:x: |
| JobRankCommand                   | 兵種ランク       | :white_check_mark: 5<br>:x: | Checks if class is a base, special or advanced class. |
| JobRankLowCommand                | 下級職         | :white_check_mark:<br>:x: | Base Class if JobData.MaxLevel is 20, Special Class if JobData.MaxLevel is greater than 20. |
| JobRankHighCommand               | 上級職         | :white_check_mark: 5<br>:x: | Promoted or Advanced Class. |
| OverlapCanRemoveCommand          | 配置除去可能      | :white_check_mark: 26-27<br>:x: 0-25? | Checks if terrain unit is in can be removed. |
| TerrainDefenseCommand            | 地形防御        | :white_check_mark: 3<br>:x: 22 | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| TerrainAvoidCommand              | 地形回避        | :white_check_mark: 3<br>:x: 22 |
| WeaponAvoidCommand               | 武器回避        | :white_check_mark:<br>:x: |
| WeaponHitCommand                 | 武器命中        | :white_check_mark:<br>:x: |
| WeaponCriticalCommand            | 武器必殺        | :white_check_mark:<br>:x: |
| WeaponSecureCommand              | 武器必殺回避      | :white_check_mark:<br>:x: |
| WeaponWeightCommand              | 武器の重さ       | :white_check_mark: 3<br>:x: |
| WeaponExpendCommand              | 武器の消費       | :white_check_mark: 3-4, 16-17<br>:x: | Can't affect weapons with unlimited uses. |
| WeaponEnduranceCommand           | 武器の耐久値      | :white_check_mark:<br>:x: |
| WeaponAttackCommand              | 武器攻撃力       | :white_check_mark: 3, 5, 8, 18<br>:x: |
| WeaponEfficacyCommand            | 武器特効        | :white_check_mark: 8<br>:x: |
| WeaponInteractCommand            | 武器相性        | :white_check_mark: 3-5, 11<br>:x: | Checks if unit has weapon advantage. |
| GoodCommand                      | 有利          | :white_check_mark: 3, 5, 11<br>:x: | Weapon advantage. |
| BadCommand                       | 不利          | :white_check_mark: 3, 5, 11<br>:x: | Weapon disadvantage. |
| WeaponLevelCommand               | 武器レベル       | :white_check_mark: 3<br>:x: |
| WeaponLevelSCommand              | Ｓ           | :white_check_mark:<br>:x: |
| WeaponLevelACommand              | Ａ           | :white_check_mark:<br>:x: |
| WeaponLevelBCommand              | Ｂ           | :white_check_mark:<br>:x: |
| WeaponLevelCCommand              | Ｃ           | :white_check_mark:<br>:x: |
| WeaponLevelDCommand              | Ｄ           | :white_check_mark:<br>:x: |
| WeaponKindCommand                | 武器の種類       | :white_check_mark: 0, 3-5, 8, 10-12<br>:x: |
| ItemKindSwordCommand             | 剣           | :white_check_mark: 3, 8, 10-11<br>:x: |
| ItemKindLanceCommand             | 槍           | :white_check_mark: 3<br>:x: |
| ItemKindAxeCommand               | 斧           | :white_check_mark: 3<br>:x: |
| ItemKindBowCommand               | 弓           | :white_check_mark: 3<br>:x: |
| ItemKindDaggerCommand            | 短剣          | :white_check_mark: 3, 11<br>:x: |
| ItemKindMagicCommand             | 魔道書         | :white_check_mark: 3-5, 10-11<br>:x: |
| ItemKindRodCommand               | 杖           | :white_check_mark: 3-4, 12<br>:x: |
| ItemKindFistCommand              | 拳           | :white_check_mark: 3<br>:x: |
| ItemKindSpecialCommand           | 特殊          | :white_check_mark: 3<br>:x: |
| RodTypeCommand                   | 杖の種類        | :white_check_mark: 3<br>:x: |
| RodTypeBasicCommand              | 基本杖         | :white_check_mark:<br>:x: | Represents all the other staffs that aren't offensive & don't heal HP? |
| RodTypeHealCommand               | 回復杖         | :white_check_mark:<br>:x: |
| RodTypeInterferenceCommand       | 妨害杖         | :white_check_mark: 3<br>:x: | Staves labeled as Offensive staves [here?](https://fireemblemwiki.org/wiki/Staff#Offensive_staves) |
| AttackAttributeCommand           | 攻撃属性        | :white_check_mark: 3, 8, 12<br>:x: |
| PhysicalAttributeCommand         | 物理属性        | :white_check_mark: 3, 8, 12<br>:x: |
| MagicAttributeCommand            | 魔法属性        | :white_check_mark: 3, 8, 12<br>:x: |
| WeaponAttributeCommand           | 武器属性        | :white_check_mark: 11<br>:x: |
| NoneAttributeCommand             | 無属性         | :white_check_mark:<br>:x: |
| FireAttributeCommand             | 炎属性         | :white_check_mark: 11<br>:x: |
| ThunderAttributeCommand          | 雷属性         | :white_check_mark: 11<br>:x: |
| WindAttributeCommand             | 風属性         | :white_check_mark: 11<br>:x: |
| IceAttributeCommand              | 氷属性         | :white_check_mark:<br>:x: |
| LightAttributeCommand            | 光属性         | :white_check_mark:<br>:x: |
| DarkAttributeCommand             | 闇属性         | :white_check_mark:<br>:x: |
| UnitAttributeCommand             | ユニット属性      | :white_check_mark:<br>:x: |
| WalkAttributeCommand             | 歩行属性        | :white_check_mark:<br>:x: |
| HorseAttributeCommand            | 騎馬属性        | :white_check_mark:<br>:x: |
| HeavyAttributeCommand            | 重装属性        | :white_check_mark:<br>:x: |
| FlyAttributeCommand              | 飛行属性        | :white_check_mark:<br>:x: |
| DragonAttributeCommand           | 竜族属性        | :white_check_mark:<br>:x: |
| EvilAttributeCommand             | 邪竜属性        | :white_check_mark:<br>:x: |
| MorphAttributeCommand            | 異形属性        | :white_check_mark:<br>:x: |
| SupportHitCommand                | 支援命中        | :white_check_mark:<br>:x: |
| SupportAvoidCommand              | 支援回避        | :white_check_mark:<br>:x: |
| SupportCriticalCommand           | 支援必殺        | :white_check_mark:<br>:x: |
| SupportSecureCommand             | 支援必殺回避      | :white_check_mark:<br>:x: |
| SupportLevelCommand              | 支援レベル       | :white_check_mark:<br>:x: |
| RangeUnitCountCommand            | 周囲のユニット数    | :white_check_mark: 0, 3, 24<br>:x: |
| RangeFriendCountCommand          | 周囲の味方数      | :white_check_mark: 0, 3, 5, 12, 18, 20, 27<br>:x: |
| RangeEnemyCountCommand           | 周囲の敵数       | :white_check_mark: 0, 3, 21, 24<br>:x: |
| FixedFriendCountCommand          | 行動済みの味方数    | :white_check_mark: 3<br>:x: | Checks if allies have acted. |
| FixedEnemyCountCommand           | 行動済みの敵数     | :white_check_mark:<br>:x: | Checks if foes have acted. |
| RangeGenderCountCommand          | 周囲の性別数      | :white_check_mark: 20<br>:x: |
| AroundGenderCountCommand         | 周囲の隣接男女数    | :white_check_mark: 3<br>:x: |
| UnitAroundCountdCommand          | 隣接ユニット数     | :white_check_mark: 5<br>:x: |
| RelianceAroundTotalCommand       | 隣接支援合計値     | :white_check_mark: 3<br>:x: |
| BattleSideCommand                | 立場          | :white_check_mark: 7, 12, 19<br>:x: | Checks for others for specific battle parameters. |
| BattleSideOffenseCommand         | 攻め          | :white_check_mark:<br>:x: | Opposite as below? |
| BattleSideDefenseCommand         | 受け          | :white_check_mark: 19<br>:x: | Checks if foes have initiated attack against others. |
| BattleSideChainOffenseCommand    | 援護          | :white_check_mark: 7, 12<br>:x: |
| BattleSideChainDefenseCommand    | 救援          | :white_check_mark:<br>:x: |
| BattleCountCommand               | 総戦闘回数       | :white_check_mark:<br>:x: |
| BattleDistanceCommand            | 戦闘距離        | :white_check_mark: 3, 11-12<br>:x: |
| BattlePinchingCommand            | 挟撃中         | :white_check_mark: 4-5<br>:x: | Used exclusively in Pincer Attack.  Checks if unit & ally are either above/below or left/right tile of foe. |
| BattleEscortCommand              | 護衛中         | :white_check_mark: 3<br>:x: | Used exclusively in Alied Defense. Checks if unit & is between ally & foe. |
| BattleArenaCommand               | 闘技場中        | :white_check_mark: 12<br>:x: | Is `闘技場中 = 0` the same as setting the IgnoreTraial [`Flag`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) |
| BattleSceneResultCommand         | 攻撃結果        | :white_check_mark: 9, 11-13<br>:x: | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| TotalResultCommand               | 総攻撃結果       | :white_check_mark: 12, 18<br>:x: |
| BattleSceneResultMissCommand     | ミス          | :white_check_mark: 9, 11-12<br>:x: |
| BattleSceneResultHitCommand      | ヒット         | :white_check_mark: 9<br>:x: |
| BattleSceneResultCriticalCommand | 必殺          | :white_check_mark: 12, 18<br>:x: |
| BattleSceneResultBreakCommand    | ブレイク        | :white_check_mark: 8, 13<br>:x: |
| BattleSceneResultEfficacyCommand | 特効          | :white_check_mark: 12<br>:x: | Checks if unit deals effective damage. |
| BattleChainAttackCountCommand    | チェインアタック回数  | :white_check_mark: 6<br>:x: 5 |
| BattleChainGuardCountCommand     | チェインガード回数   | :white_check_mark:<br>:x: |
| BattleChainAttackDefeatCommand   | チェインアタック撃破数 | :white_check_mark:<br>:x: |
| UnitAttackCommand                | ユニット攻撃力     | :white_check_mark: 3, 6-8<br>:x: |
| UnitDefenseCommand               | ユニット防御力     | :white_check_mark: 7-8<br>:x: |
| AttackCommand                    | 攻撃力         | :white_check_mark: 3, 7<br>:x: |
| DefenseCommand                   | 防御力         | :white_check_mark: 3, 8<br>:x: |
| HitCommand                       | 命中値         | :white_check_mark: 3, 5<br>:x: | Pre calc hit. |
| CriticalCommand                  | 必殺値         | :white_check_mark: 3<br>:x: | Pre calc crit. |
| SimplePowerCommand               | 威力          | :white_check_mark: 3, 5-8, 10<br>:x: 11, 12 | Mid calc. Commonly referred to as true damage when `ActOperations="+;"` & true defense when `ActOperations="-;"`.  If unit has + as it's act operations, it usually means they will deal + whatever number is inserted in `ActValues`.<br><br>DamageCommand however has final say in what the damage turns out to be.<br><br>If any `SID` is causing SimplePower to go below 1, even if the minimum is set to 1 in Calculator.xml, enemies will ignore you in Maddening. You'll also need those skills' [`ActOperations="=;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) & have the max [Function](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Math-Functions) & the number 1 in `ActValues` . |
| SimpleHitCommand                 | 命中率         | :white_check_mark: 3, 7, 12<br>:x: | Post calc hit. Maddening mode enemies will attack if the minimum in Calculator.xml `Param 命中率計算` is 1. |
| SimpleCriticalCommand            | 必殺率         | :white_check_mark: 3, 7, 12<br>:x: | Post calc crit. [`ActOperations="-;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) doesn't affect Command? Instead you can have [`ActOperations="=;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) & subtract it in `ActValues`. |
| AvoidCommand                     | 回避値         | :white_check_mark: 3, 5<br>:x: |
| SecureCommand                    | 必殺回避        | :white_check_mark: 3<br>:x: | Affects Dodge. |
| ContinuousCommand                | 攻撃速度        | :white_check_mark: 2, 15<br>:x: |
| HealCommand                      | 回復          | :white_check_mark: 12<br>:x: |
| DamageCommand                    | ダメージ        | :white_check_mark: 11-12<br>:x: | Post calc. Has final say in what the damage will be. If it equals 0, then that means damage will likely be 0.<br><br>Name on its own affects damage taken, usually has [`Action="2"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#action)<br><br>Name with `相手の` prefix, `相手のダメージ`, usually has [`Action="2"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#action) affects damage dealt. |
| BattleTimesCommand               | 手番回数        | :white_check_mark: 3-6, 11-13, 15<br>:x: 1, 2 | Affects Order. |
| ActionCountCommand               | 行動回数        | :white_check_mark: 3, 5-6, 11<br>:x: |
| AttackCountCommand               | 攻撃回数        | :white_check_mark: 3, 5-7, 11<br>:x: |
| TotalDamageCommand               | 総ダメージ       | :white_check_mark:<br>:x: |
| TotalOrderCommand                | 総手番回数       | :white_check_mark: 6-7, 11-12<br>:x: |
| TotalActionCommand               | 総行動回数       | :white_check_mark: 7, 11<br>:x: |
| TotalAttackCommand               | 総攻撃回数       | :white_check_mark: 11-12<br>:x: |
| TemporaryCommand                 | 一時変数        | :white_check_mark: 8, 12, 18<br>:x: | Used as a temporary variable. |
| SkillIndexCommand                | スキル         | :white_check_mark:<br>:x: |
| UnitSkillCommand                 | スキル所持       | :white_check_mark: 0, 3-6, 8-12, 15, 18-19, 24, 27<br>:x: 20-22 | There may be a limit to how much you can repeat this in any `Condition` field. If you need to repeat this just have this command check for a dummy skill instead.<br><br>Is able to check during battle for skills self or other gain during battle (see Hobble), but is very limited in its ability to do so? |
| SkillCorrectCommand              | スキル確率補正     | :white_check_mark: 3<br>:x: | This as an `ActName` doesn't affect skills that use ProbabilitySkill that are just [`Flag`s?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) Those being Bonded Shield, Dual Assist(+), Seconds?, Lost & Found. Doesn't affect the chances of skills with GodSkillCorrectCommand as a `Condition`.  |
| GodSkillCorrectCommand           | 神将スキル確率補正   | :white_check_mark: 3<br>:x: |
| ProbabilitySkillCommand          | スキル確率       | :white_check_mark: 0, 3, 6, 8-12 17-18 26-27<br>:x: |
| ProbabilityGodSkillCommand       | 神将スキル確率     | :white_check_mark: 9<br>:x: | Only used in Divine Pulse(+) in vanilla. |
| BlowRatioCommand                 | 吹き飛ばし率      | :white_check_mark: 3<br>:x: | Always set to 100 in vanilla, but can be changed. |
| BlowDistanceCommand              | 吹き飛ばし距離     | :white_check_mark: 3, 10<br>:x: | All that is required is that SimplePower is at least 1. `相手のダメージ` can be 0. If edited, can be inflicted even if unit misses. |
| PersonIndexCommand               | 個人          | :white_check_mark:<br>:x: |
| UnitPersonCommand                | 個人判定        | :white_check_mark: 3, 20, 27<br>:x: | Checks for PID. |
| JobIndexCommand                  | 兵種          | :white_check_mark:<br>:x: |
| UnitJobCommand                   | 兵種判定        | :white_check_mark: 0, 24<br>:x: | Checks which class unit is in, specifically JID. |
| UnitGodCommand                   | 紋章士判定       | :white_check_mark:<br>:x: | Checks for specific emblem, specifically GID? |
| ReciveAttackCountCommand         | 被攻撃累積数      | :white_check_mark: 7<br>:x: | Used exclusively in Great Aether Dragon class type version. |
| BattleLastTargetCommand          | 最終戦闘相手      | :white_check_mark: 3<br>:x: | Used in Simple Minded & Charmer. Only checks if regular attack was dealt, does not include engage attacks or chain attacks even if those [`Flag`s](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) were set. |
| BattleDeadCommand                | 死亡          | :white_check_mark:<br>:x: |
| BattleAliveCommand               | 生存          | :white_check_mark: 17-18<br>:x: |
| BattleReviveCommand              | 復活          | :white_check_mark:<br>:x: |
| DifficultyCommand                | 難易度         | :white_check_mark:<br>:x: |
| DifficultyNormalCommand          | ノーマル        | :white_check_mark:<br>:x: |
| DifficultyHardCommand            | ハード         | :white_check_mark:<br>:x: |
| DifficultyLunaticCommand         | ルナティック      | :white_check_mark:<br>:x: |
| GameModeCommand                  | ゲームモード         | :white_check_mark:<br>:x: |
| GameModeCasualCommand            | カジュアル       | :white_check_mark:<br>:x: |
| GameModeClassicCommand           | クラシック       | :white_check_mark:<br>:x: |
| VsyncCommand                     | vsync         | :white_check_mark:<br>:x: |
| TurnCommand                      | ターン          | :white_check_mark: 0, 27<br>:x: |

</details>

### UnitStatus
<details>
<summary>Click</summary>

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
<details>
<summary>Click</summary>

The following are a list of noteworthy skills that the game uses in Engage attacks, status application, etc.

</details>

### Engage Attacks
<details>
<summary>Click</summary>

`SID_エンゲージ技_汎用設定` | Generic Engage Attack Settings<br>
Sets the following default values for engage attacks:
|||
|-|-|
| Hit Rate: | 100% |
| Crit Rate: | 0% |
| Moves (Number of rounds): | 1 |
| Attacks per round (for engage multi-hits): | 1 |
| Actions (Number of attacks per attack i.e. brave): | 1 |
| Opponent Moves (Counters): | 0 |

`SID`s in God.xml `EngageAttack` are able to show up as commands regardless of [`Timing`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing), but need to be switch to normal command [`Timing`s](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) outside of God.xml `EngageAttack`s.

</details>

### Not Dummy Skills
<details>
<summary>Click</summary>

All? of these skills appear to be dummy skills but are actually not. The game searches for the string within `SID` to execute their function somewhere else.
| Skill.xml Name | Name Ingame or [DeepL Translation](https://www.deepl.com/en/translator) | Description |
|-|-|-|
| SID_主人公 | SID_Protagonist | Set in Person.xml, in Alear's `CommonSids`. |
| SID_リーダー | SID_Leader | Somehow, bosses have this skill. Bane & Lethality's `Condition` check if foes don't have this skill. |
| SID_立往生 | SID_Stuck | Set in Person.xml, in various bosses' `CommonSids`. |
| SID_不死身 | SID_Immortality | Set in Person.xml, in Chapter 2 & Chapter 26 1st phase boss `CommonSids`. |
| SID_死亡会話存在敵 | SID_Enemy with Death Dialogue | Set in Person.xml, in various bosses' `CommonSids`. |
| SID_強制死亡 | SID_Forced Death | Set in Person.xml, in Chapter 0 Alear & Fell Xenologue Nel & Nil's `CommonSids`. |
| SID_鍵開け | Door | Allow units to open doors. This skill is set in Job.xml, in Thief's `Skills`. |
| SID_踊り | Dance | Allows unit to Dance. Set in Job.xml, in Dancer's `Skills`. |
| SID_ブレス | SID_Breath | Set in Item.xml, in the `EquipSids` of various breath weapons, S level Cannonball & Fell Xenologue final boss weapon `EquipSids`. |
| SID_地形ダメージ無効 | SID_Terrain Damage Immunity | When units with Armored class type are engaged with Emblem Tiki, they gain this skill. |
| SID_異形兵 | SID_Abnormal Soldier | Likely related to the Corrupted. |
| SID_大好物 | Favorite Food | Allows unit to gain full Engage Charge after unit consumes item. May only work if Meal's Item.xml [`UseType="2"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#itemdata) |
| SID_竜石装備 | SID_Dragon Stone Equipment | This skill must be set in Job.xml `Skills` so units can use Dragonstones. You'll also need Person.xml entries for every person you want to be able to transform as well as AssetTable.xml entries. Attached is an incomplete zip: [Dragonstones Animations For Everyone.zip](https://github.com/user-attachments/files/23143760/Dragonstones.Animations.For.Everyone.zip) You'll need to put the XML entries into proper XML files. |
| SID_弾丸装備 | SID_Bullet Equipment | This skill must be set in Job.xml `Skills` so units can use Cannonballs.<br><br> If you want units to use Cannonballs & Dragonstones but under certain conditons, you have to be very specific.<br><br>For example, if you want it so that `SID_竜石装備` & `SID_弾丸装備` is disabled when unit isnt engaged with a specific emblem, you have to have a specific `SID` written in God.xml `EngageSkills` that the `SyncConditions` of `SID_竜石装備` & `SID_弾丸装備` refer to when syncing to a skill with higher `Priority`. Check data block below. |
| SID_契約 | Contract | Allows unit to use Contract, gained when engaged with Emblem Veronica. |
| SID_エンチャント | SID_Enchant | Allows unit to use Weapon/Item Surge. Enchanter skill.|
| SID_輸送隊 | Convoy | Allows unit to access Convoy. Enchanter skill. |
| SID_追加アイテム1 | SID_Additional Item 1 | Set in Item.xml `EquipSids` of Dragonstones & Nel's Fell Xenologue's dragon breaths. |
| SID_三級長_アラドヴァル | SID_Third-Grade Leader_Aradval | Set in Item.xml in the `EquipSids` of Areadbhar. |

Skill below also checks if units are in a specific class.

```
			<Param Out="" Sid="SID_Engaged_With_Leif" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_敵エンゲージ技ダメージ軽減;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_竜石装備" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="スキル所持(&quot;Engaged_With_Leif&quot;) == 0 &amp;&amp; 兵種判定(&quot;マージカノン&quot;);" SyncSids="SID_Disable_Equip_Dragonstones;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Disable_Equip_Dragonstones" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_弾丸装備" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="スキル所持(&quot;Engaged_With_Leif&quot;) == 0 &amp;&amp; (兵種判定(&quot;裏邪竜ノ娘&quot;) || 兵種判定(&quot;裏邪竜ノ子&quot;));" SyncSids="SID_Disable_Equip_Cannonballs;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Disable_Equip_Cannonballs" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

`SID_Engaged_With_Leif` is synced to `SID_敵エンゲージ技ダメージ軽減` because God.xml `EngageSkills` has a hardcoded limit of 2 `SID`s.

</details>

## To Do List/Need Testing
<details>
<summary>Click</summary>

Will fill this list out eventually, but things that require testing or research are currently marked as such. 

Identifying terminology:

|||
|-|-|
| **Needs research**| The specific changes, or full extent of changes, made by a certain value are unknown. |
| **Needs testing** | The specific changes made by a certain value are generally understood, but require further testing to be confirmed. |

Here are two skills that confuse wexiyeb618, taken from their [gamedata edit pack.](https://gamebanana.com/mods/495866) Can they reach their full intention with just XML edits?

```
[MSID_H_StaffChip]
Each time unit uses staff on
self/allies/foes, foe & their
adjacent allies' HP are
reduced by their Max HP * 0.2.
Foe's HP can't go below 1.
```

Note that everyone in wexiyeb618's gamedata editpack has Self Healing as in innate skill.

```
			<Param Out="" Sid="SID_StaffChip_Trigger_WithFoe" Name="MSID_StaffChip" Help="MSID_H_StaffChip" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="自己回復" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="4" Target="1" Frequency="0" Stand="0" Action="1" Condition="武器の種類 == 杖" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IsFoe_Was_StaffChip_Triggered;" RemoveSids="" SyncConditions="" SyncSids="SID_StaffChip_Trigger_WithAlly;SID_Give_ToFoes_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf;SID_Give_ToAllies_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="2048" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_StaffChip_Trigger_WithAlly" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="自己回復" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="4" Target="2" Frequency="0" Stand="0" Action="1" Condition="武器の種類 == 杖" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_IsAlly_Was_StaffChip_Triggered;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="2048" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IsFoe_Was_StaffChip_Triggered" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="1" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_IsAlly_Was_StaffChip_Triggered" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="1" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Give_ToFoes_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="20" Target="1" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Give_ToAllies_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="20" Target="2" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="SID_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes;" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_If_Foe_Had_StaffChip_Minus_20Percent_MaxHP_ToAllies_AndSelf" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="18" Target="0" Frequency="0" Stand="0" Action="0" Condition="スキル所持(&quot;IsFoe_Was_StaffChip_Triggered&quot;)" ActNames="HP;" ActOperations="=;" ActValues="max(HP - 相手のMaxHP*0.2, 1);" AroundCenter="1" AroundTarget="1" AroundCondition="" AroundName="相手のHP" AroundOperation="=" AroundValue="max(相手のHP - 相手のMaxHP*0.2, 1)" GiveTarget="1" GiveCondition="" GiveSids="" RemoveSids="IsFoe_Was_StaffChip_Triggered;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="1" RangeAdd="0" RangeExtend="0" Flag="2049" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_If_Ally_Had_StaffChip_Minus_20Percent_MaxHP_ToFoes" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="18" Target="0" Frequency="0" Stand="0" Action="0" Condition="スキル所持(&quot;IsAlly_Was_StaffChip_Triggered&quot;)" ActNames="" ActOperations="" ActValues="" AroundCenter="1" AroundTarget="2" AroundCondition="" AroundName="相手のHP" AroundOperation="=" AroundValue="max(相手のHP - 相手のMaxHP*0.2, 1)" GiveTarget="1" GiveCondition="" GiveSids="" RemoveSids="IsAlly_Was_StaffChip_Triggered;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="1" RangeAdd="0" RangeExtend="0" Flag="2049" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
```

When staves like Fortify & Nodus are used, the staff chip will only be applied against one foe. The foe that gets their HP chipped is priortized by being beside the ally with the least amount of HP. What happens when two allies have the least amount of HP? Why does this happen?

```
[MSID_H_PrivateSkill_El]
Every time foe initiates combat against
ally Nel can support with, grants
Crit+17 to unit (max Crit+102).
Effect lasts for one battle.
Skill icon pops up start of phase
& during battle if effect is active.
```

###### Timing 19 Data Block

```
			<Param Out="" Sid="SID_守護者" Name="MSID_PrivateSkill_El" Help="MSID_H_PrivateSkill_El" CommandName="MSID_PrivateSkill_El" CommandHelp="MSID_H_PrivateSkill_El" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="19" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;) || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;Nel_Has_Crit_FromPersonal&quot;) == 0" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_守護者_効果;SID_守護者2;" RemoveSids="SID_守護者;" SyncConditions="" SyncSids="SID_Remove_Nel_PersonallSkillPlus_Give_Base;SID_守護者_アイコン表示判定用_T27;SID_守護者_アイコン表示判定用_T5;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="16384" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者2" Name="MSID_PrivateSkill_El" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="守護者" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="19" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果&quot;) == 1" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_守護者_効果2;SID_守護者3;" RemoveSids="SID_守護者2;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="16384" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者3" Name="MSID_PrivateSkill_El" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="守護者" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="19" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果2&quot;) == 1" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_守護者_効果3;SID_守護者4;" RemoveSids="SID_守護者3;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="16384" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者4" Name="MSID_PrivateSkill_El" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="守護者" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="19" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果3&quot;) == 1" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_守護者_効果4;SID_守護者5;" RemoveSids="SID_守護者4;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="16384" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者5" Name="MSID_PrivateSkill_El" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="守護者" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="19" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果4&quot;) == 1" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_守護者_効果5;SID_守護者6;" RemoveSids="SID_守護者5;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="16384" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者6" Name="MSID_PrivateSkill_El" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="守護者" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="19" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="1" AroundTarget="1" AroundCondition="相手の立場 == 受け &amp;&amp; (相手の個人判定(&quot;ディアマンド&quot;) || 相手の個人判定(&quot;ミスティラ&quot;) || 相手の個人判定(&quot;ヴェイル&quot;) || 相手の個人判定(&quot;セレスティア&quot;) || 相手の個人判定(&quot;リュール&quot;)  || 相手の個人判定(&quot;ラファール&quot;) || 相手の個人判定(&quot;イル&quot;)) &amp;&amp; スキル所持(&quot;守護者_効果5&quot;) == 1" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_守護者_効果6;SID_守護者;" RemoveSids="SID_守護者6;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="1" RangeO="99" RangeAdd="0" RangeExtend="0" Flag="16384" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Nel_Has_Crit_FromPersonal" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_効果" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="1" Layer="0" Order="0" Cycle="6" Life="1" Timing="3" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="必殺値;" ActOperations="+;" ActValues="17;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_Nel_Has_Crit_FromPersonal;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="65" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_効果2" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="2" Layer="0" Order="0" Cycle="6" Life="1" Timing="3" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="必殺値;" ActOperations="+;" ActValues="34;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_Nel_Has_Crit_FromPersonal;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="65" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_効果3" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="3" Layer="0" Order="0" Cycle="6" Life="1" Timing="3" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="必殺値;" ActOperations="+;" ActValues="51;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_Nel_Has_Crit_FromPersonal;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="65" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_効果4" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="4" Layer="0" Order="0" Cycle="6" Life="1" Timing="3" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="必殺値;" ActOperations="+;" ActValues="68;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_Nel_Has_Crit_FromPersonal;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="65" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_効果5" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="5" Layer="0" Order="0" Cycle="6" Life="1" Timing="3" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="必殺値;" ActOperations="+;" ActValues="85;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_Nel_Has_Crit_FromPersonal;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="65" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_効果6" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="6" Layer="0" Order="0" Cycle="6" Life="1" Timing="3" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="必殺値;" ActOperations="+;" ActValues="102;" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="SID_Nel_Has_Crit_FromPersonal;" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="65" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="65536" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_Remove_Nel_PersonallSkillPlus_Give_Base" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="18" Target="0" Frequency="0" Stand="2" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="SID_守護者;" RemoveSids="SID_守護者2;SID_守護者3;SID_守護者4;SID_守護者5;SID_守護者6;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="1" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_アイコン表示判定用_T27" Name="MSID_PrivateSkill_El" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="守護者" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="27" Target="0" Frequency="0" Stand="0" Action="0" Condition="スキル所持(&quot;Nel_Has_Crit_FromPersonal&quot;)" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="1" GiveCondition="" GiveSids="" RemoveSids="SID_個人ダミー;" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
			<Param Out="" Sid="SID_守護者_アイコン表示判定用_T5" Name="MSID_PrivateSkill_El" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="守護者" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="5" Target="0" Frequency="0" Stand="0" Action="0" Condition="スキル所持(&quot;Nel_Has_Crit_FromPersonal&quot;)" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="64" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="汎用スキル" InheritanceCost="0" InheritanceSort="0" />
```

Why is it that when an ally doesn't defeat a foe who initiated, then can't defeat another foe who initiated within the same enemy phase, `IconLabel` pops up more than once & unit gains more than one buff?

</details>

### XML Symbols
<details>
<summary>Click</summary>

Certain special symbols are not translated when viewing the raw text of an XML document. This is not an issue if you are using EngageXml to view the files in an xlsx document. 

These are the symbols and their definitions: 
| Special Character | Format |
|-------------------|--------|
| < (less-than) | &amp;lt; |
| > (greater-than) | &amp;gt; |
| & (ampersand) | &amp;amp; |
| ' (apostrophe) | &amp;apos; |
| " (double-quote) | &amp;quot; |

It should be noted that this is still easily readable, as all symbols are just their English names abbreviated and surrounded by ‘&’ and ‘;’. 

Inequality symbols may also be combined with ‘=’ like so:<br>
&amp;lt;=	| <=<br>
&amp;lt;=	| >=
</details>

### Basic Terminology
<details>
<summary>Click</summary>

The following are **brief** descriptions of basic terminology/concepts that you should understand to take full advantage of the skills document.

**Boolean** - A data type in programming that can only be true or false. 

**Int** - Short for integer. A data type that represents a whole number. Positive or negative. Not to be confused with the int() function, which returns a whole integer from its inputs.

**Operand** - Any value/variable that is manipulated by an operator. 

</details>

### Operators
<details>
<summary>Click</summary>

There are various operators you can use in conditions and/or skill functions.

Including the operators in [Operation](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation), you can use % & these logical operators.

| Symbol | Operator | Description |
|--------|----------|-------------|
| % | Modulus | Returns the remainder when dividing one value by another. |
| &&  | Logical AND | Returns true only if both operands are true.  |
| &#124;&#124; | Logical OR | Returns true if either operand is true. |
| ^ | Logical XOR | Returns true if only one but not both of the operands. Unused in Engage. |
| == | Comparison Operator | Returns true if both operands are equal  |
| > | Greater Than | If the left operand is greater than the right operand, returns true. In x>y, if x is greater than y, returns true.  |
| < | Less Than | If the left operand is less than the right operand, returns true. In x&lt;y, if x is less than y, returns true.  |
| >= | Greater Than/Equal To | If the left operand is greater than or equal to the right operand, returns true. |
| <= | Less Than/Equal To | If the left operand is less than or equal to the right operand, returns true. |
| !=  | Not Equal To | If the left operand is not equal to the right operand, equals true. |

</details>

### Common Math Functions
<details>
<summary>Click</summary>

Here are some very basic explanations of common math commands you may see or are usable in the skills file. Mainly for people who are familiar with the mathematical concepts, but not with the programming terminology. If you don’t understand any of them, look for resources online. 

x etc can be a number, or an expression that is calculated before the function is performed.

| Function | Description |
| -------- | ----------- |
| `min(x, y..)` | Returns the smallest listed value. |
| `max(x, y..)` | Returns the largest listed value. |
| `round(x)` | Rounds a number to the nearest integer. |
| `abs(x)` | Returns the absolute value of a number (the signless value). |
| `int(x)` | Rounds down a number to the nearest integer. |
| `sqrt(x)` | Returns the square root of a number. |
| `pow(x, y)` | Raises number (x) to a specified power (y) and returns the result. |
| `log(x, y)` | Returns the logarithm of a number (x) with a specified base (y). |
| `exp(x)` | Returns the exponential of x if put as the power of e (~2.71828). |
| `strlen([string])` | Returns the length of the string. |
| `rand(x, y)` | Returns a random number where x and y are the range. (Inclusive) |

</details>

### Common Skill Data Types
<details>
<summary>Click</summary>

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

### Skill Command Translations
<details>
<summary>Click</summary>

Provided by Araragi [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

</details>

## Credits
<details>
<summary>Click</summary>

Portions of this page was written with information from community documentation [found here.](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd)

Originally authored by Draz, the original credits have been appended here. Some contributors from this document may not be properly credited and are encouraged to add their names and contributions to these credits if desired.

</details>

### Community Documentation Credits
<details>
<summary>Click</summary>

* Author: `Draz`

Thanks to the following contributors:

| Contributors | Contributions |
|--------------|---------------|
| `ZS`  `ltranc` `Bad`  | Additions |
| `RutileMarmot/Hydra` `picky—BA` `triabolical` `Erin Rose` | Additions, Testing |
| `Astro` | Sprite Dumping |
| `Heritor` | Useful Knowledge |
| `Deklou` [`Fire Emblem Wiki`](https://fireemblemwiki.org/wiki) `Alphys` | Findings |
| `Trais Nerv` `50% Cat 50% Girl`  `Hale's Own Troll` `Noob` | Additions & maybe Testing? Unknown |

Everyone else who fixed mistakes in the [Google Doc](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd) & to all who helped who remain anonymous.

With information from Araragi’s [Skill Enums](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/Enums.md) & [Skill Acts documentation.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

</details>