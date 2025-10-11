# Skill.xml

This page is a work in progress.

While this page contains unique info, there may be things that could be added to this page somewhere within the server messages of the [Fire Emblem Divorce Discord server](https://discord.gg/aP6xWBvCtQ) or the [old Discord server.](https://discord.gg/5ANBhPS) Please look at all resources & test things yourself first before asking questions in the [Fire Emblem Divorce Discord server.](https://discord.gg/aP6xWBvCtQ)

A breakdown of Skill.xml and relevant enums for fields. Much of the info here is tried & tested but you may run into mistakes, things that haven't been reported or not 100% accurate.

Regardless if you run into these things, we highly encourage you to double check everything written & edit the page!

While you can do a lot by editing this file, there's stuff you can only do with [code mods.](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading)

## Blank Skill Line
A blank skill line for simple copy and pasting with default values from RutileMarmot/Hydra.

```
<Param Out="" Sid="SID_MonkeSeeMonkeDo" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
```

You can use this skill & edit as you follow along or you copy a similar skill to the one you have in mind & edit it so that it works the way you want it to.

Looking at other people's mods is a great way to inspire yourself & learn how to make skills.

When you're adding new skills & they don't need to be anywhere else, to make it work with [Draconic Vibe Crystal: Runtime Randomizer + More,](https://gamebanana.com/mods/502630) make sure to put them to at the end of Skill.xml so the plugin can detect emblem stat bonuses properly. Skills should not be added in between Eirika's twin skills or Edelgard emblem gambits. New skills/Items are required to have a valid [MSID/MIID](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) and not be hidden to be in the randomization pool. The plugin should indicate any bad skills/items when randomizing.

## Fields

| Group | Fields | 
|-------|--------|
| Naming | `Out` - Unknown & unused, its data type is PublicFile.<br><br>`SID` - A unique ID to identify and assign skills. If within the string after `SID_` matches the name of an `IconLabel`, that becomes the `IconLabel` of the skill.<br>Total Possible Unique Skill/`SID`s: 4096<br><br>`Name` - A Message ID to give the skill a name that will be displayed on UI. If you want your `IconLabel` to pop up during activation, this is required! Time Crystal & just the [Battle Info Command Window](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/216994/), (not the Action Command Window) use this string.<br><br>`Help` - A Message ID to give the skill help text displayed to describe the skill's effects.<br><br>`CommandName` - A Message ID to give the skill a name in the Action Command Window (alongside Wait, Engage, etc) during battle.<br><br>`CommandHelp` - A Message ID to give the skill a brief description in the Action Command Window.<br><br>`CommandWarning` - A Message ID to give a notification when a command is selected and cannot be activated. Used for Hector's Piercing Glare. Only works with `Timing` 22 & 24.<br><br>[Click here to see how you get `Name`, `Help`, `CommandName`, `CommandHelp`, `CommandWarning` to show ingame.](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) |
| Grouping | `RootCommandSid` - The root command of a skill. Used for Corrin/Camilla's Dragon Veins. You select this skill command to access other skill commands. Mostly a dummy skill. This skill will not show in the command menu if unit doesn't have at least 1 sub command. Only works with `Timing` 21-23. Cannot have a `RootCommandSid` within a `RootCommandSid`. |
| Icons | [`IconKind`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconKind) & [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)<br><br>`IconBmap` - The icon used in the battle map on the bottom right of the tile the map character model is on. The same place where Poison icons are placed. The game just uses the pictures labeled as Effect Icons located [here](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) as `IconBmap`'s, but anything can be used as an `IconBmap`. As long as you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites). |
| Basic [Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Enums) | `Priority` - Skills with higher priorities take precedent over skills with lower priority. Used for upgrading skills such as Vantage to Vantage+. Leave at `0` if skill does not have an upgrade.<br><br>Skills like Speedtaker and Level Boost that swap out sub-skills to increase in power work by being next to each other and in ascending priority order in Skill.xml. The cap for this type of `Priority` is 50.<br>Maximum Number Skill Groups: 255 (Skills with priorities from 1 up to 50)<br><br>If you have a [`BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadState) that can be cured by [`UseType="18"` &/or `AddType="18"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#itemdata) in a `Priority` chain like in Speedtaker's buffs, & you have a dummy skill with lower `Priority` & no [`BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadState), once cured, the dummy skill goes away too.<br><br>In addition, there is a special priority system starting at 100 that is used by Veronica's book of worlds which allows skills to stack on top of each other instead of overriding the previous one.<br><br>[`Layer`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Layer) [`Order`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Order)<br><br>[`Cycle`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle) & [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life)<br><br>[`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) [`Frequency`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Frequency) [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| [Conditionals](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Conditionals) | `Condition` - What needs to be fulfilled in order for the skill to take effect. The game doesn't accept `Condition`s like these, maybe because the game can't check if two different Skill acts added together are greater than something? `(技 + 幸運) &gt;= 50` |
| Act Attributes | `ActNames` - What parameter about the skill/unit/enemy/etc will be modified by the skill. Each `ActName` is separated by a semicolon.<br><br>[`ActOperations`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - What operation will be done to `ActNames`. Separated by a semicolon.<br><br>`ActValues` - The value by which `ActNames` are modified by with respect to `ActOperations`. |
| Arounds | [`AroundCenter`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundCenter) [`AroundTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundTarget)<br><br>`AroundCondition` - Same as `Condition` but for an area around the `AroundCenter`.<br><br>`AroundName` - Same as `ActNames` but for an area around the `AroundCenter`.<br><br>[`AroundOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - Same as `ActOperation` but for an area around the `AroundCenter`.<br><br>`AroundValue` - Same as `ActValues` but for an area around the `AroundCenter`. |
| Gives/SID Manipulation | [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget)<br><br>`GiveCondition` - Conditions that must be fulfilled for `GiveTarget` to receive `GiveSids`. Copies what's written in `Condition`.<br><br>`GiveSids` - The SIDs that will be given to `GiveTarget`. Skills with `Timing`s 2-16 have the skill set here given after combat/staff use, like if the skill was given at `Timing="18"`.<br><br>`RemoveSids` - The SIDs that will be removed from `GiveTarget`. `Timing="20"` skills may not be able to be removed if inserted here.<br><br>`SyncConditions` - Conditions required to be met for `SyncSids` to be received by a unit. If invalid &/or written incorrectly, the game will automatically sync the skill. Can't use &#124;&#124; or &amp;amp;&amp;amp; if there are no skills in `ChangeSids`?<br><br>`SyncSids` - The SIDs that will be synced to a unit. Usually done in favor of `GiveSids` for Engage Attack bonuses. Can't sync to the same SID more than once.<br><br>`RebirthSid` - Unused. The skill set here is gained outside of combat (& staff use?) when the skill it's set in reaches the end of its `Life`.<br><br>There's something called Age which is related to this but is used for [code modding.](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading)<br>If skill matches cycle mask (combining multiple cycles into one value) then, Skill's Age + 1<br>If Skill's Life < Skill's Current Age then give Rebirth Skill and remove the skill from the array<br>Age gets updated by cycle. If Age is equal/greater than Life then give Rebirth<br>Age Limit: 255<br><br>`EngageSid` - Allows skills to be upgraded when engaging with an Emblem. Unknown how it fully works but is used to upgrade Eirika/Ephraim's Brace skills into Eclipse Brace.<br><br>`ChangeSids` - Allows skills to switch between other ones. Primarily used for Eirika and her skills. Whatever skill is written first left to right is the skill units will start with.<br><br>If there are more than two `SID`s within `ChangeSids`, the emblem equipped will automatically switch to a different character & skill start of each turn. |
| [Class Skill Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#class-skill-attributes) | `CooperationSkill` `HorseSkill` `CovertSkill` `HeavySkill` `FlySkill` `MagicSkill` `PranaSkill` `DragonSkill` |
| Range Attributes | `AttackRange` - The attack range of Area of Effect skills. [Defined in Range.xml.](https://discord.com/channels/1081322520516493384/1261795133230153728/1353475256093900833)<br><br>`OverlapRange` - Range used for skills that overlap with terrain. The terrain set is defined in `OverlapTerrain`.<br><br>`OverlapTerrain` - Terrain that is set in the `OverlapRange`. Defined in Terrain.xml.<br><br>`ZocRange` - The range of the skill's Zone of Control.<br><br>[`ZocType`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ZocType) |
| Work Attributes | [`Work`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Work)<br><br>[`WorkOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - The mathmatical operation done on `Work`.<br><br>`WorkValue` - The value that the `WorkOperation` will be done to `Work`. |
| Misc. Attributes | [`Power`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Power)<br><br>`Rewarp` - The number of spaces a unit can warp. Used for Warp Ragnarok.<br><br>`Removable` - The number of spaces a unit can move. Used for Canter.<br><br>`VisionCount` - The number of doubles spawned. Used for Call Doubles.<br><br>`Cost` - The amount of Engage turn spent to use this skill. Used for the Combat Arts of Edelgard, Dimitri and Claude. |
| Movement Attributes | `MoveSelf` - The number of spaces a unit will move when using this skill. Used in Advance & Swap. Can allow self to move through walls. When integer is over 0, Smash effect is disabled.<br><br>`MoveTarget` - The number of spaces a target unit will move when using this skill. Used in Reposition. Can't allow target to move through walls if `Timing="21"`, but can if `Timing="22"`. When integer doesn't equal 0, Smash effect is disabled.<br><br>When `MoveSelf` & `MoveTarget` don't equal 0, the values likely only apply during `Timing` 21 & 22.|
| Secondary Range Attributes | [`RangeTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#RangeTarget)<br><br>`RangeI` - The inner range of effect of the skill. `RangeI="0"` means it starts at the same tile as the target unit.<br><br>`RangeO` - The outer range of effect of the skill.<br><br>`RangeAdd` - Extends the range of `RangeTarget` by this many spaces. Used in Wind God.<br><br>`RangeExtend` - Extends the area of effect for `RangeTarget` by this many spaces. Used in Augment. |
| Efficacy Attributes | [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) [`Efficacy`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Efficacy)<br><br>`EfficacyValue` - The damage multiplier caused by this skill to `Efficacy` type. Commonly `3` for most effectiveness skills.<br><br>`EfficacyIgnore` - Ignores effectiveness damage from this value. |
| Bads | [`BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadState) & [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore) |
| Weapon Selection | [`WeaponProhibit`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#WeaponProhibit) |
| [Stat Enhancements](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) | `EnhanceLevel` `EnhanceValue.Hp` `EnhanceValue.Str` `EnhanceValue.Tech` `EnhanceValue.Quick` `EnhanceValue.Luck` `EnhanceValue.Def` `EnhanceValue.Magic` `EnhanceValue.Mdef` `EnhanceValue.Phys` `EnhanceValue.Move` |
| [Weapon Level Buffs](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Weapon-Level-Buffs) | `WeaponLevel.None` `WeaponLevel.Sword` `WeaponLevel.Lance` `WeaponLevel.Axe` `WeaponLevel.Bow` `WeaponLevel.Dagger` `WeaponLevel.Magic` `WeaponLevel.Rod` `WeaponLevel.Fist` `WeaponLevel.Special` |
| Leftover Attributes | `EquipIids` - Forces the equipment of a certain `IID`. Used commonly in some Engage Attacks such as Warp Ragnarok & Summon Heroes. Works with `Timing` 21-22. <br><br>[`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Effect)<br><br>`InheritanceCost` - The SP required to inherit the skill from an Emblem.<br><br>`InheritanceSort` - The position of a skill in the inheritance list. Lower values are higher on the list. |
| [Miscellaneous](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Miscellaneous) | [Skill Commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Commands) [Unit Status](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#UnitStatus)<br><br>[Noteworthy Skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Noteworthy-Skills) [Engage Attacks](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Engage-Attacks) [Not Dummy Skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Not-Dummy-Skills)<br><br> [To-Do List/Needs Testing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#To-Do-ListNeed-Testing)<br><br> [XML Symbols](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#XML-Symbols) [Basic Terminology](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Basic-Terminology) [Operators](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operators) [Common Math Functions](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Math-Functions) [Common Skill Data Types](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Skill-Data-Types) [Skill Command Translations](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Command-Translations) [Credits](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Credits) |

## Enums
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Various enums for fields. Not all enums are presented here as they are relevant to other xml datas in addition to Skill. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

### IconKind
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The type of icon, the default value is `0`. Used for effectiveness at a value of `1`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | [These](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211076/) [pictures](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211077/). |
| 1 | Efficacy | [The pictures labeled as Effectiveness Balloons.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) |
| 2 | Category | Unknown & unused. |

### IconLabel
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The icon the skill will use. Icons are automatically assigned by `SID` but this field can give a skill a different icon. Anything can be used as `IconLabel`, as long as its `IconKind="0"` and you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites).

If the `IconLabel` of a class skill has lower `Priority` & is syncing to a skill with higher `Priority`, & its `SyncConditions` are fulfilled, the `IconLabel`s' colors will be dulled, like how it is when a unit doesn't have enough SP to inherit a skill. When `SyncConditions` aren't fufilled, the `IconLabel` will only get its color back in Unit Details. The color will come back outside of Unit Details when a phase passes.  

<img width="1280" height="720" alt="Skill_Icon_With_Dulled_Colors" src="https://github.com/user-attachments/assets/a3f90650-791c-453a-b964-26435e15740a" />

### Layer
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Unknown & Unused.
| Value | Term | Description |
|-------|------|-------------|

| 1 | A |  |
| 2 | B |  |
| 4 | C |  |
| 8 | D |  |

### Order
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) When the skill will do its effects. Higher order means it will take priority over other effects. For example, Unit A attacks Unit B. Unit A has a skill to increase damage by 3 and Unit B has a skill that halves damage. If A's skill has a higher order than B, then the damage gained by the skill will NOT be halved.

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

### Life
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) How long a skill last in accordance to its `Cycle`.

### Cycle
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) When the skill is advanced in its `Life`. Tied to `Life`, **needs research.**

Determines when a skill expiration counter (starts at 0) should go +1. When this counter reaches the value determined in `Life`, the skill expires. E.g., `Cycle=”7” Life=”4”` means that a skill will expire after the unit with the skill initiated four battles.

Try adding +1 to `Life` if the skill isn't working the way the you want it to.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | If `Condition` is fulfilled, skill is also active outside of chapters/skirmishes. |
| 1 | Map | Refers to the duration of a chapter. |
| 2 | PhaseBefore | Counter goes up at the beginning of turn. |
| 3 | PhaseAfter | Counter goes up at the end of turn. Is there a significant difference between `Cycle="2"` & `Cycle="3"`? |
| 4 | Fixed | Refers to when a unit finishes its action. Skill is removed at the end of phase or start of the next phase. |
| 5 | Engaged | Used in Attuned. Counts engage durations. |
| 6 | Battled | Counter goes up after every battle of the unit (unclear, needs research). If unit has no weapon or has weapon unequipped, no `Life` is removed? Staves cannot remove a `Life` of skills with this `Cycle`.  |
| 7 | BattledOf | Counter goes up after a battle the unit initiated. Staves cannot remove a `Life` of skills with this `Cycle`. If this or the `Cycle` right above & IgnoreEngageAttacking [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) are set, the Engage Attack will not remove a `Life`. |
| 8 | BattledDf | Counter goes up after a battle the foe initiated. |

### Timing
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) When the skill activates or is in effect. [What is **Order**, **Action**, & **Attack**?](https://github.com/DivineDragonFanClub/Lythos/wiki/The-Art-of-Battle-%E2%80%90-Skills-and-Combat)

During combat animation, a maximum of 6 `IconLabel`s can pop up at once.
<img width="1280" height="720" alt="Timing_5_Max_Skill_Icons" src="https://github.com/user-attachments/assets/820d30b7-370e-4d9a-b40c-b761d9ac7a18" />

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Unknown/**Needs Testing** Is there a significant difference between this Timing & `Timing="1"`? |
| 1 | Always | Skill is always active. Used in skills that affect [`EnhanceValue.`Stats](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements), skills that sync to skills that affect [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore) & Wind God. It doesn't seem `Timing="1"` is necessary for those type of skills to work. |
| 2 | BattleBefore | Skill can activate before battle calculations are taken into effect, and specifically used for Attack Speed related skills, such as Air Raid, Chaos Style, and the enemy-only Darting Blow and Darting Stance. |
| 3 | BattleDetail | Skill can activate just before battle calculations are done for the pre-battle information screen. Used for many skills, including Fairy-Tale Folk, Fair Fight, Share Spoils, etc. |
| 4 | BattleInvoke | **Needs testing.** Used in Hold Out, World Tree, Divine Speed, Echo, Let Fly & Great Sacrifice. |
| 5 | BattleStart | Activates at the start of battle, typically for checks used during damage calculations. Used in Merciless.<br><br>Very similar to `Timing="3"`, except when there is a skill icon attached, the icon will also fully show for the duration of the combat animation.<br><br>A maximum of 9 of these skill icons can be on screen. [Picture link.](https://github.com/user-attachments/assets/820d30b7-370e-4d9a-b40c-b761d9ac7a18)<br><br>If [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) doesn't equal 2, [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) can't equal 2. |
| 6 | OrderStart | **Needs testing.** Used in Moved To Tears, `SID_旋風`, skill that enables brave attacks for brave weapons, Wind Adept, Break Defenses sub skills, Engage Attacks & other.  |
| 7 | ActionStart | **Needs testing.** Frequently used in skills with the EnableChaining flag enabled, used in Momentum & Engage Attacks. [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)s can pop up at the start of chain attacks during this `Timing`. |
| 8 | AttackStart | **Needs testing.** On some skills that trigger before an attack, like Sandstorm and Grasping Void. |
| 9 | AttackBranch | **Needs testing.** Used in ‘Divine Pulse’, Sure Strike, Fallen Star & Surge's equip skill. |
| 10 | HitBefore | Skill can activate just before a unit is about to be hit. Used in skills such as Smash+. |
| 11 | HitAfter | Skill can activate after unit is hit. Used in skills such as Hobble. Even though the Break status can be inflicted in other `Timing`'s, this specific `Timing` enables the Break text to show in the battle forecast & the Break animation. |
| 12 | HitAffect | Skill can activate as an additional effect during a hit. Used in skills such as Sol or Back At You. |
| 13 | AttackEnd | Skill can activate after an attack has finished. Used only in Break Defense. |
| 14 | ActionEnd | **Needs testing.** Unused on any skills in Version 2.0.0. Activates probably after an action is finished? |
| 15 | OrderEnd | **Needs testing.** Used exclusively in Alacrity. Activates after an order is finished? |
| 16 | BattleEnd |**Needs testing.** Unused on any skills in Version 2.0.0. |
| 17 | BattleResult | Skill activates after battle finishes, effects after battle exp/item gain. Used in skills like ‘Void Curse’ and the ‘Get 500G’ type skills. |
| 18 | BattleAfter | Usually used for skills that have after battle effects like Draconic Hex, Dreadful Aura, and Savage Blow. Can execute `ActNames` & `AroundName` at the same time. |
| 19 | Around | Skill activates when condition occurs around the unit after battle/staff use. Used in skills such as ‘Get Behind Me’.<br><br>If you want to make a skill like Speedtaker using this `Timing`, you have to give a near copy of this skill, (it still needs a different `SID`) & the stat buff for each copy. The skill can trigger up to 6 times in a phase.<br><br>Can't execute `ActNames` & `AroundName` at the same time, if both can execute, will only execute `ActNames`. |
| 20 | Support | Skill is active constantly (assuming conditions are fulfilled), providing support to nearby allies. Used in skills such as ‘Mentorship’.<br><br>A maximum of 11 Skill Effect Icons can be shown at a time.<br><br>The game will prioritize showing skill icons that are located higher in the Skill.xml file, if you go over 11 Skill Effect icons.<br><br> Cannot give a skill with a `Timing` of 20 or over.<br><br>In order for a Skill Effect Icon to show up on the top left, a skill with `Timing="20"` has to have a skill in its `GiveSids`. The skill given can be a skill that does nothing. |
| 21 | BattleCommand | Skill is activated when using a specific command menu selection that affects combat. Typically for combat art skills and gambits. Used in skills such as ‘Echo’, ‘Flame Gambit’ and ‘Run Through’.<br><br>If you want to give skills that last more than a battle, you need the skill within the `GiveSids` of the `Timing="21"` skill to be the skill that gives the skill that lasts more than just a battle. |
| 22 | ActionCommand | Skill is activated when using a specific command menu selection that forces the unit to commit an action. Another unit must be in range in order for command to show up. Typically for movement/reposition skills. Used in skills such as Swap, Shove & Pivot.<br><br>When [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) doesn't equal 1 or 2, the skill can be used against anyone & the battle forecast will show the combat forecast against that unit, but they don't actually fight. You can't disable this through XML edits but you can make the skill so that the forecast doesn't show them fighting each other. This is through giving the unit themselves a skill that affects the battle forecast. This seems to be the only type of skill that can be given to self using this `Timing`.<br><br>Doesn't accept Numbers in `Condition`? |
| 23 | OverlapCommand | **Needs testing.** Skill is activated when using a specific command menu selection that affects nearby tiles. Used in Corrin/Camilla’s Dragon Veins.<br><br>Can't give skills using this `Timing`. Can't be used if `OverlapRange` has Emblem Energy tile within range.<br><br>Only checks for `Condition`s if https://github.com/UndertaleAlphys/DragonVeinFix is installed. |
| 24 | SupportCommand | Skills with this `Timing` must have their [`Target="2"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) in order to work.<br><br>Skill is activated when using a specific command menu selection that affects the unit &/or nearby allies. Even if [`GiveTarget="1"`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) will give skills to allies if `RangeO` is at least 1.<br><br>Used in Byleth’s ‘Instruct’ skills & ‘Shield Gambit’. |
| 25 | FixedNone | **Needs testing.** Skill is activated after the unit waits without attacking or using an item. Used in ‘Lifesphere’ & Alfred’s ‘Self-Improver’.<br><br>Syncing to a skill with the Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) disables skill from triggering. |
| 26 | FixedDone | Skill activates after unit acts or waits only on their own phase, and conditions are filled. Used in ‘Quality Time’, ‘Groundswell’ and ‘Lost & Found’ |
| 27 | PhaseStart | Activates skill at the start of the unit's turn only during their own phase. Used in ‘Curious Dance’ and ‘Fell Spirit’.<br><br>Can't `GiveSids` if [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) doesn't equal 1. |

### Target
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Who the skill will affect. Relative to the skill owner.

| Value | Term | Description |
|-------|------|-------------|
| 0 | Target | Likely self-target. |
| 1 | Enemy | Targets an enemy. |
| 2 | Friend | Targets an ally. If `RangeI="0"`, also affects self. |
| 3 | Destroy | Targets destructible terrain. See Ike’s Demolish. |
| 4 | Pierce | Targets a line of enemies. See Sigurd’s Override. |
| 5 | Range | Targets enemies at range. See Corrin’s Torrential Roar, Soren’s Cataclysm. |
| 6 | Around | Targets the space around the skill user. See Camilla’s Dark Inferno. |
| 7 | Overlap | Targets the space the skill user is currently on. See Corrin’s Dragon Vein for most movement types. |

### Frequency
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Used exclusively on Camilla’s Dragon class type bonus Soar. Don't know what it does.
```csharp
	public enum Frequencies
	{
		Every = 1,
		First = 2,
		Last = 4,
		Mask = 7
	}
```

### Stand
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Skill may require a certain side to initiate action to activate.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who initiates action. |
| 1 | Offense | Skill activates if unit initiates action. |
| 2 | Defense | Skill activates if foe initiates action. |

### Action
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Skill's activation may be dependent on who is acting.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who is acting. |
| 1 | Offense | Skill activates during unit's action. |
| 2 | Defense | Skill activates during foe's action. |

### Conditionals
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The condition field is the second most important/complicated attribute type a skill can have. It determines the conditions required for the skill to activate, if any. If the logical expression listed in the condition field is TRUE (fulfilled), the skill will be able to activate.<br>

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

### Operation
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) If editing Skill.xml, ignore Value.

| Value | Term | Skill.xml Symbol |
|-------|------|------------------|
| 1 | Equal | = |
| 2 | Add | + |
| 3 | Sub | - |
| 4 | Mul | * |
| 5 | Div | / |

### AroundCenter
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) [s8] Defines the center of the skill’s area of effect (AOE), of where `AroundName`, `AroundOperation` and `AroundValue` will occur.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | There is no AOE center. (Set for non-aoe skills) |
| 1 | Self | AOE centered around the unit. |
| 2 | Target | AOE centered around the enemy. |
| 3 | Link | AOE centered around linked unit. See Attuned. |

### AroundTarget
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) [s8] Defines the target of skill’s area of effect (AOE)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | AOE affects no one. (Set for non-aoe skills). |
| 1 | Friend | AOE only affects allied units. |
| 2 | Enemy | AOE only affects enemy units. |
| 3 | Both | AOE affects all units within range. |

### GiveTarget
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The target of `GiveCondition` & `GiveSids`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Usually follows whatever the [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) of the skill is, if [`Target="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target), then the skill[s] within `GiveSids` are given to enemies, etc... |
| 1 | Self | Skill is given to the current unit. |
| 2 | Chain | Skill is given to units participating in user’s combat via chain attack. Used exclusively in ‘All for One [Dragon]’. |
| 3 | Around | **Needs testing.** Gives skill to target (can be self), and those around target. Used in ‘Dreadful Aura’, ‘Attuned’ and ‘Racket of Solm’. |
| 4 | Dance | **Needs testing.** Gives skill to target if target is the recipient of a dance. Used exclusively in ‘Special Dance’. |

### Class Skill Attributes
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields)
Class Skill Attributes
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

If you want the "Type Bonus!" text to display with inherited skills, use the appropiate `SyncConditions` to sync to the class type bonus skills that have higher `Priority`. Then, have a dummy skill (which doesn't need to be connected to the base skill) that has the class type bonus skills in the correct `ClassTypeSkill` identifier. Click [here](https://discord.com/channels/1081322520516493384/1261795133230153728/1411289877248475189) to see example (scroll down) Thanks `Alphys`!

### ZocType
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The enum that determines what happens in `ZocRange`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | CostMin | Movement cost through the zone of control is reduced to 1. (See Clear the Way).  |
| 2 | CostMax | Unsure if this sets the zone of control to have movement costs be an absurdly high value of say 100, or something else. |
| 3 | NotMove | Prevents enemies moving to the spaces of the zone of control. See Piercing Gaze. |

### Work
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) This value determines what will be done by `WorkOperation` and `WorkValue`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | ItemHealScale | Modifies healing done by items **(or skills? Needs Testing).** Used exclusively in Celine’s ‘Gentle Flower’. |
| 2 | JobGrowChange | Modifies growth rates given by the unit's class. Used exclusively in Jean’s ‘Expertise’. |
| 3 | TotalGrowChange | Modifies either personal growth rates or combined personal+class growth rates (super likely to be the latter but requires research for confirmation). Used exclusively in Tiki’s ‘Starsphere’. |

### Power
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Said to increase damage for engage attacks but changing the `Power` value doesn't change the damage? Also set for skills that don't affect damage, which don't seem to affect those types of skills anyway. Maybe the game devs had previous plans for these skills, scrapped them, then forgot to make the `Power="0"` again?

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

### RangeTarget
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The weapon `Kind` that will be targeted by `RangeAdd` and `RangeExtend`. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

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

### Flag
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) A value used to determine various effects, uses and properties of skills. Typos in flag names such as `OnlyRecvoerRod` are intentional and are representative of what is obtained from the game itself. Flags can be combined.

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
| 4194304 | ForceLateOrder | This flag is set on the スマッシュ Smash property skill (that great weapons have) and Tiki Breath skills; these all have the 追撃不可 Cannot Followup property skill. As per description, this forces the unit with this skill to always attack last in combat if the user initiates combat.<br><br>For some reason, having this flag enabled in the Smash property skill causes the game to always follow the rules of the スマッシュ skill if the Smash effect is used elsewhere. You can remove this restriction by editing `SID_スマッシュ`, remove the flag and insert a skill with this flag using [`GiveTarget="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) & `GiveSids`.<br><br>Credits to Deklou for [finding](https://gamebanana.com/mods/488454) this. |
| 8388608 | EachSupport | This flag is set on Vander’s Alabaster Duty, Clanne’s Verdant Faith & Framme’s Crimson Cheer.<br><br>It appears to function as follows: if the unit with the flag-active skill gives another unit another skill via GiveSids, the unit giving the skill will also receive it. If one unit gives another unit a skill through GiveSids, gives skill to both units (Vander/Clanne/Framme personals)<br><br>Doesn't share [`EfficacyIgnore`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Efficacy) |
| 16777216 | Reactable | This flag is set on Edelgard’s Raging Storm (the trigger effect) and Houses Unite+ (the move again effect). Think of it as a Galeforce enabling flag.<br><br>If a unit has a [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) 21 or 24 skill that gives a Reactable skill & a [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill with that gives different skills active at the same time, the [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill won't give skills. |
| 33554432 | Remagicable | This flag is set on Celica’s Echo. Allows a second combat action but second action forces unit to use to use tomes. |
| 67108864 | BeforeMove | This flag is set on Roy’s Advance. This appears to allow movement prior to combat (as opposed to say the Swordmaster’s Run Through or Dimitri Bond Ring’s Paraselene). |
| 134217728 | AllowChainAttack | This flag is set on the チェインアタック許可 Can Chain Attack property skill. Pretty straightforward. |
| 268435456 | AllowChainGuard | This flag is set on the チェインガード許可 Can Chain Guard property skill. No prizes for guessing what this does.<br><br>When Chain Guard triggers, the Calculator.xml `Param` `チェインガードダメージ` executes its `Function`.  |
| 536870912 | AllowEngageGuard | This flag is set on Lucina’s Bonded Shield. As you’d expect, allows a unit to take a hit similar to Chain Guard, but with the Bonded Shield perk of taking no damage.<br><br>Can activate an unlimited number of times per turn. <br><br>Only active when the enemy initiates combat.<br><br>If unit that has the Bonded Shield skill has the skill active but is broken, skill can't activate.<br><br>If you edit the game so that you're able to be broken on player phase. Unit will not be able to access the Bonded Shield Command. Requires unit to be engaged (needs confirmation)<br><br>When Dual Guard triggers, the Calculator.xml `Param` `エンゲージガードダメージ` executes its `Function`.  |
| 1073741824 | ForceChainAttack | This flag is set on the 強制チェインアタック１マス / ２マス / ３マス Force Chain Attack Within 1 / 2 / 3 Spaces skills, that are associated with Chrom’s Giga Levin Sword+ (the Chain Attack effect), and Lucina’s All For One (with the 3 range being specific to Dragon type).<br><br>This as expected forces all (allied) units within the defined radius to participate in a Chain Attack. |
| 2147483648 | JoinChainAttack | This flag is set on Lucina’s Dual Assist, the Divine Paralogue specific version of Robin’s Other Half, and what appears to be a pack attack skill for Phantom Wolves.<br><br>This allows the unit with this flag-active skill to participate in a chain attack outside of their standard attack range (needs further testing when the Phantom Wolves arrive). Interestingly this doesn’t seem to be active on any skill or item relating to Lyn’s Doubles. |
| 4294967296 | RangeReliance | This flag is set on Corrin’s Quality Time. Unsure what the Range part implies at this stage, since Quality Time only affects directly adjacent allies, but otherwise this flag allows support (Reliance) points to be gained. |
| 8589934592 | PickupReliance | This flag is set on Byleth’s Lost and Found. Basically contains the functioning of the skill. If Lost & Found is edited to activate all the time, who the skill holder gains support points with seems to be RNG that is generated at the start of the chapter/skirmish. Resetting the chapter resets this specific set of RNG? |
| 17179869184 | MoveCostFree | This flag is set on Sigurd’s Covert type Gallop. It ignores all standard terrain movement costs (though will need a bit more research to double check if it affects otherwise impassable terrain). |
| 34359738368 | MoveEnemyPass | This flag is set on the Thief’s Pass, and like its namesake allows a unit to pass through enemies. |
| 68719476736 | ResetDisorder | This flag is set on Tiki’s Lifesphere and Qi Adept type Divine Blessing, as a means to reset negative status effects. Bizarrely it’s not used in Micaiah’s Qi Adept type Great Sacrifice… |
| 137438953472 | ItemHealAround | This flag is set on Citrinne’s Generosity. Needs more research, but appears to give the effect of a healing item to surrounding units (as defined by the `RangeI` & `RangeO` parameters).|
| 274877906944 | ItemHealGive | This flag is set on Etie’s Energized. Needs more research, but appears to to trigger the skill’s effect (though Energized uses a `GiveSids` parameter specifically) after using a healing item.<br><br>If this skill is the start of a "skill bloodline" and a skill with the Reactable flag enabled is in `GiveSids`, it won't work unless you're beside Alear. When you're beside Alear & it activates, it can constantly give you an extra action until your HP becomes full & items that heal HP can no longer be used.<br><br>You can get it to function like expected, [with something like this.](https://discord.com/channels/1081322520516493384/1261795133230153728/1361917530473496586) |
| 549755813888 | SelfHealRod | This flag is set on the High Priest’s Self-Healing, and likely enables staff users to target themselves with healing staves. |
| 1099511627776 | OnlyRecvoerRod | This flag is set on Hortensia’s Big Personality. While the description says it only affects healing staves, it affects all staves except Rescue. Grants +1 vision bonus when Illume is used. [Source of Illume info.](https://fireemblemwiki.org/wiki/Big_Personality) |
| 2199023255552 | DecayEnhance | This flag is set on skill effects that have a decaying stat boost or penalty that is reduced by 1 each time a [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) is removed, which is eventually gone when [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life) is 0.<br><br>Flag is used in the effect of Pure Water, Seal X skills, & Draconic Hex. |
| 4398046511104 | SubEngageCountLimit | This flag is set on the Divine Dragon’s Divine Spirit, and appears to have the same effect as the Deep Synergy bonus from Bond 20 with Emblems - that is, reducing the maximum engage meter count by 1. |
| 8796093022208 | ReverseCount | This flag is set on Timerra’s Racket of Solm. Its actual function is unknown and needs more research. |
| 17592186044416 | ReCooking | This flag is set on Bunet’s Seconds?. Needs more research, but appears to trigger specifically after eating a Meal. |
| 35184372088832 | BasisSkill | Skill’s modifiers to HP, Str, Mag, Dex, Spd, Def, Res, Lck, Bld, Mov, Hit, Crit, Avoid, Dodge do not apply a blue/red color on the stat and do not display as an effect granted by a Skill. (Used on the -10 Hit/Avoid and -20 Hit/Avoid Skills granted to enemies on Normal Mode) |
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
| 127168 | IgnoreMask | Combines IgnoreSimulation, IgnoreTraial, IgnoreTraining, IgnoreMultiAttacking, IgnoreAlone, IgnoreNoEngageAttacking, & IgnoreEngageAttacking? |

### Efficacy
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Grants effectiveness to a certain enemy type. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

### BadIgnore
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Grants immunity to this value of `BadState`.

### BadState
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields)
This value sets status conditions if the skill is present on a unit. Some for sure & maybe all `BadState`s can be combined together?

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Needs testing. Likely does nothing. |
| 1 | Poison | Poison effect. Adds an additional point of damage to DMG result if the inflicted unit takes additional DMG. |
| 2 | SeverePoison | Poison effect - two stacks. Adds two additional points of damage to DMG result if the inflicted unit takes additional DMG. |
| 4 | DeadlyPoison | Poison effect - three stacks. Adds three additional points of damage to DMG result if the inflicted unit takes additional DMG. |
| 7 | PoisonMask | **Needs testing.** Is the combination of all three poison flags? (1+2+4) |
| 8 | Heal | **Needs testing.** Used on Unyielding skills and Renewal. Triggers auto healing/start of turn recovery. |
| 16 | Sleep | **Needs testing.** When unit is inflicted, unit will have their action removed start of turn, but can be refreshed through Dances? Also, while unit's oBody model will get its color back, unit cannot fight back in opposite phase? |
| 32 | Silence | Silence effect. Stops unit from using tomes or staves. |
| 64 | Charm | **Needs testing.** Unused in version 2.0.0. When unit is inflicted, unit tries to move toward allies & fight them? When 2 or more allies are inflicted, they will move towards & try to battle each other? |
| 128 | Confusion | **Needs testing.** Causes units on the same team to attack other units on the same team.  |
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
| -2147483648 | IgnoreDebug |  |

### WeaponProhibit
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Prohibits the use of certain weapon types for the skill. Commonly used to limit weapons for Engage Attacks. Values can be combined.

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

### Stat Enhancements
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Increases or decreases the value of stats. In the base game this increase is limited to 20 from all sources, but the value can be any integer between -40 to 40. A number like -21 can remove a +20 boost, -1 more of the same stat.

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

### Weapon Level Buffs
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Increases the weapon level of `Weapon`. This can allow units to use weapons they can't wield due to their class weapon restrictions & class weapon ranks. Used in Micaiah's Cleric skill. Any integer above 1 will only work if skill is 1st generation, cannot be given or synced to.

If a Item.xml `WeaponLevel` is edited to be higher than a Job.xml `MaxWeaponLevel.`Weapon, it causes units to have those weapons unequipped before the chapter/skirmish starts. They won't be able to equip them, basically becoming statues.

The most clean way to fix this issue with just XML edits is to have a skill set for all Job.xml `Style`s, `Skills`, excluding None Style, which can be connected through a dummy skill. This skill must have lower `Priority` skill that sets all WeaponLevel except `WeaponLevel.None` to 5 that has its `SyncConditions="ターン == 0 || 軍 == １軍;"`, syncing to a dummy skill with higher `Priority`. Like the skill [linked here.](https://discord.com/channels/1081322520516493384/1154934346520739860/1375507643715817544)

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

### Effect
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) [String] The effect that is displayed when the skill is active during a battle. Controls visual/sound effects for the skill, which can play on skill activation, shoot and hit. These are controlled in effect.xml, which you can modify to create your own ‘custom’ (to an extent) effects. General, Synchro & Engage effects differences unknown. While many Effects are unused in Skill.xml, they can all be used in it. They likely can't be used with all [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s. Can also be used in [Chapter scripts.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)

Table of existing skill effects from Effect.xml (Translations are from [DeepL.](https://www.deepl.com/en/translator)

[Linked](https://vimeo.com/1115247180) is a video showcasing some of these `Effect`s outside of combat. Video made using [Test Skill Effects.zip](https://github.com/user-attachments/files/22506574/Test.Skill.Effects.zip)

[To run the zip.](https://github.com/Raytwo/Cobalt/wiki/Managing-your-Mods)

:white_check_mark: = Effect can be played, :x: = Effect can't be played

| JP Sequence Name | English Translation | Effect Description | [Timing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s |
|------------------|---------------------|--------------------| ---------------------------------------------------------------------------------- |
| エフェクト無し | No effect | Sometimes even if your skill contains the Invisible flag, you'll still see an orange effect & hear the pop up sound. This disables that completely. Also having the `Effect` be just blank seems to do the same thing. | Doesn't play effect likely for all `Timing`s. |
| 汎用スキル | General Skill | Used in most skills. | :white_check_mark:<br>:x: 24 |
| 汎用ヒットスキル | General Hit Skill | Unused in Skill.xml & Chapter scripts. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180) | :white_check_mark: 24<br>:x: |
| シンクロスキル | Synchronization Skill | Used for Emblem sync skills. | :white_check_mark:<br>:x: 24 |
| エンゲージスキル | Engage Skill | Used in skills active when engaged with Emblems. | :white_check_mark:<br>:x: 24 |
| 毒ヒットスキル | Poison Hit Skill | Used in `SID_毒`, `SID_猛毒` & `SID_沈黙`. These skills are found weapons & skills that gives foes poison, a.k.a. in Item.xml `GiveSids`. <br>[Effect in action outside of combat.](https://vimeo.com/1115247180#t=2s) | :white_check_mark: 10, 24<br>:x: |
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

# Miscellaneous
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Various resources for aspects of the skills file. In most cases meant to only be refreshers, not to teach you to understand their full use.

## Skill Commands
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Skill Commands are the basis of skill modification. In simple terms, most, but not all, of these can be put into `Condition`, `GiveCondition`, `SyncConditions` `ActNames` & `ActValues`. This data primarily comes from `triabolical`, so thanks to them for compiling this data. For more detail, check out the [Engage Skill Commands Google Sheet](https://docs.google.com/spreadsheets/d/10csLzRQrtT3fhB7hSSR7oQRxzUdnLFi9LQOj_08lJlQ/edit?gid=0#gid=0).

You can't always copy & paste command names & expect them to work, you should search them in Skill.xml to see how they're written. Not all of these Skill Commands are used but they may be used in other people's edited Skill.xmls so search those too.

There are more skill commands [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

:white_check_mark: = Skill Command can be used, :x: = Skill Command can't be used

| Class Name                       | Name(s)     | [Timing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s | Notes |
|----------------------------------|-------------|------------------------------------------------------------------------------------|-------| 
| PosXCommand                      | X           | :white_check_mark: 2<br>:x: |
| PosZCommand                      | Z           | :white_check_mark: 2<br>:x: |
| PosLowXCommand                   | x           | :white_check_mark:<br>:x: |
| PosLowZCommand                   | z           | :white_check_mark:<br>:x: |
| ForceCommand                     | 軍           | :white_check_mark: 0, 3<br>:x: |
| GenderCommand                    | 性別          | :white_check_mark: 3, 20<br>:x: |
| MapPhaseCommand                  | フェイズ        | :white_check_mark:<br>:x: |
| UnitIdentCommand                 | 識別子         | :white_check_mark: 20<br>:x: |
| LevelCommand                     | レベル         | :white_check_mark: 3, 5 <br>:x: |
| InternalLevelCommand             | 内部レベル       | :white_check_mark:<br>:x: |
| JobInternalLevelCommand          | 兵種の内部レベル    | :white_check_mark:<br>:x: |
| TotalLevelCommand                | 総レベル        | :white_check_mark:<br>:x: |
| GodLevelCommand                  | 神将レベル       | :white_check_mark: 20<br>:x: |
| GodGoodWeaponCommand             | 紋章士の得意武器    | :white_check_mark: 8<br>:x: |
| GodEngagingCommand               | エンゲージ中      | :white_check_mark: 0, 8, 12, 21, 27<br>:x: |
| ExpCommand                       | 経験値         | :white_check_mark:<br>:x: |
| HPCommand                        | HP          | :white_check_mark: 0-1, 3-5, 9, 12, 18, 24-27<br>:x: |
| MaxHPCommand                     | MaxHP       | :white_check_mark: 0-1, 3-5, 12, 18, 24-27<br>:x: |
| StrCommand                       | 力           | :white_check_mark: 2-3, 7-8, 10, 18<br>:x: |
| TechCommand                      | 技           | :white_check_mark: 2-3, 6, 8-9, 12<br>:x: |
| QuickCommand                     | 速さ          | :white_check_mark: 2-3, 5, 11<br>:x: |
| LuukCommand                      | 幸運          | :white_check_mark: 0, 2-3, 8-11, 17, 26<br>:x: |
| DefCommand                       | 守備          | :white_check_mark: 2-3, 8<br>:x: | Doesn't consider TerrainDefense? |
| MagicCommand                     | 魔力          | :white_check_mark: 2-3, 7, 8, 10, 18<br>:x: |
| MdefCommand                      | 魔防          | :white_check_mark: 2-3<br>:x: | Doesn't consider TerrainDefense? |
| PhysCommand                      | 体格          | :white_check_mark: 3-7, 22<br>:x: |
| LinkStrCommand                   | 連動の力        | :white_check_mark:<br>:x: |
| LinkTechCommand                  | 連動の技        | :white_check_mark:<br>:x: |
| LinkQuickCommand                 | 連動の速さ       | :white_check_mark:<br>:x: |
| LinkLuukCommand                  | 連動の幸運       | :white_check_mark:<br>:x: |
| LinkDefCommand                   | 連動の守備       | :white_check_mark:<br>:x: |
| LinkMagicCommand                 | 連動の魔力       | :white_check_mark:<br>:x: |
| LinkMdefCommand                  | 連動の魔防       | :white_check_mark:<br>:x: |
| LinkPhysCommand                  | 連動の体格       | :white_check_mark:<br>:x: |
| JobRankCommand                   | 兵種ランク       | :white_check_mark: 5<br>:x: |
| WeaponWeightCommand              | 武器の重さ       | :white_check_mark: 3<br>:x: |
| WeaponKindCommand                | 武器の種類       | :white_check_mark: 0, 3-5, 8, 10-12<br>:x: |
| WeaponExpendCommand              | 武器の消費       | :white_check_mark: 3-4, 16-17<br>:x: | Can't affect weapons with unlimited uses. |
| WeaponEnduranceCommand           | 武器の耐久値      | :white_check_mark:<br>:x: |
| WeaponAttackCommand              | 武器攻撃力       | :white_check_mark: 3, 5, 8, 18<br>:x: |
| WeaponEfficacyCommand            | 武器特効        | :white_check_mark: 8<br>:x: |
| RodTypeCommand                   | 杖の種類        | :white_check_mark: 3<br>:x: |
| RodExpCommand                    | 杖経験値        | :white_check_mark:<br>:x: |
| TerrainDefenseCommand            | 地形防御        | :white_check_mark: 3<br>:x: 22 | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| WeaponHitCommand                 | 武器命中        | :white_check_mark:<br>:x: |
| WeaponAvoidCommand               | 武器回避        | :white_check_mark:<br>:x: |
| WeaponInteractCommand            | 武器相性        | :white_check_mark: 3-5, 11<br>:x: |
| WeaponLevelCommand               | 武器レベル       | :white_check_mark: 3<br>:x: |
| AttackAttributeCommand           | 攻撃属性        | :white_check_mark: 3, 8, 12<br>:x: |
| WeaponAttributeCommand           | 武器属性        | :white_check_mark: 11<br>:x: |
| UnitAttributeCommand             | ユニット属性      | :white_check_mark:<br>:x: |
| SupportHitCommand                | 支援命中        | :white_check_mark:<br>:x: |
| SupportAvoidCommand              | 支援回避        | :white_check_mark:<br>:x: |
| TerrainAvoidCommand              | 地形回避        | :white_check_mark: 3<br>:x: 22 |
| WeaponCriticalCommand            | 武器必殺        | :white_check_mark:<br>:x: |
| WeaponSecureCommand              | 武器必殺回避      | :white_check_mark:<br>:x: |
| SupportCriticalCommand           | 支援必殺        | :white_check_mark:<br>:x: |
| SupportSecureCommand             | 支援必殺回避      | :white_check_mark:<br>:x: |
| SupportLevelCommand              | 支援レベル       | :white_check_mark:<br>:x: |
| MoveDistanceCommand              | 移動距離        | :white_check_mark: 3, 7<br>:x: |
| MoveTypeCommand                  | 移動タイプ       | :white_check_mark: 2<br>:x: |
| RangeUnitCountCommand            | 周囲のユニット数    | :white_check_mark: 3<br>:x: |
| RangeFriendCountCommand          | 周囲の味方数      | :white_check_mark: 0, 3, 12, 18, 20, 27<br>:x: |
| RangeEnemyCountCommand           | 周囲の敵数       | :white_check_mark: 0, 3<br>:x: |
| FixedFriendCountCommand          | 行動済みの味方数    | :white_check_mark: 3<br>:x: |
| FixedEnemyCountCommand           | 行動済みの敵数     | :white_check_mark:<br>:x: |
| RangeGenderCountCommand          | 周囲の性別数      | :white_check_mark: 20<br>:x: |
| AroundGenderCountCommand         | 周囲の隣接男女数    | :white_check_mark: 3<br>:x: |
| UnitAroundCountdCommand          | 隣接ユニット数     | :white_check_mark: 5<br>:x: |
| RelianceAroundTotalCommand       | 隣接支援合計値     | :white_check_mark: 3<br>:x: |
| BattleSideCommand                | 立場          | :white_check_mark: 7, 12, 19<br>:x: |
| BattleCountCommand               | 総戦闘回数       | :white_check_mark:<br>:x: |
| BattleDistanceCommand            | 戦闘距離        | :white_check_mark: 3, 11-12<br>:x: |
| BattlePinchingCommand            | 挟撃中         | :white_check_mark: 4-5<br>:x: |
| BattleEscortCommand              | 護衛中         | :white_check_mark: 3<br>:x: |
| BattleArenaCommand               | 闘技場中        | :white_check_mark: 12<br>:x: | Is `闘技場中 = 0` the same as setting the IgnoreTraial [`Flag`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) |
| OverlapCanRemoveCommand          | 配置除去可能      | :white_check_mark: 26<br>:x: 23|
| BattleSceneResultMissCommand     | ミス          | :white_check_mark: 9, 11-12<br>:x: |
| BattleSceneResultHitCommand      | ヒット         | :white_check_mark: 9<br>:x: |
| BattleSceneResultCriticalCommand | 必殺          | :white_check_mark: 12, 18<br>:x: |
| BattleSceneResultBreakCommand    | ブレイク        | :white_check_mark: 8, 13<br>:x: |
| BattleSceneResultEfficacyCommand | 特効          | :white_check_mark: 12<br>:x: |
| BattleSceneResultCommand         | 攻撃結果        | :white_check_mark: 9, 11-13<br>:x: | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| BattleChainAttackCountCommand    | チェインアタック回数  | :white_check_mark: 6<br>:x: |
| BattleChainGuardCountCommand     | チェインガード回数   | :white_check_mark:<br>:x: |
| BattleChainAttackDefeatCommand   | チェインアタック撃破数 | :white_check_mark:<br>:x: |
| UnitAttackCommand                | ユニット攻撃力     | :white_check_mark: 3, 6-8<br>:x: |
| UnitDefenseCommand               | ユニット防御力     | :white_check_mark:<br>:x: |
| AttackCommand                    | 攻撃力         | :white_check_mark: 3, 7<br>:x: |
| DefenseCommand                   | 防御力         | :white_check_mark:<br>:x: |
| HitCommand                       | 命中値         | :white_check_mark: 3, 5<br>:x: |
| CriticalCommand                  | 必殺値         | :white_check_mark: 3<br>:x: |
| AvoidCommand                     | 回避値         | :white_check_mark: 3, 5<br>:x: |
| SecureCommand                    | 必殺回避        | :white_check_mark: 3<br>:x: |
| ContinuousCommand                | 攻撃速度        | :white_check_mark: 2, 15<br>:x: |
| SkillCorrectCommand              | スキル確率補正     | :white_check_mark: 3<br>:x: | This as an `ActName` doesn't affect skills that use ProbabilitySkill that are just [`Flag`s?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) Those being Bonded Shield, Dual Assist(+), Seconds?, Lost & Found. Doesn't affect the chances of skills with GodSkillCorrectCommand as a `Condition`.  |
| GodSkillCorrectCommand           | 神将スキル確率補正   | :white_check_mark: 3<br>:x: | Only used in Divine Pulse(+) in vanilla. |
| ProbabilitySkillCommand          | スキル確率       | :white_check_mark: 0, 3, 6, 8-12 17-18 26-27<br>:x: |
| ProbabilityGodSkillCommand       | 神将スキル確率     | :white_check_mark: 9<br>:x: |
| SimplePowerCommand               | 威力          | :white_check_mark: 3, 5-8, 10<br>:x: 11, 12 | If any skill is causing SimplePower to go below 1, even if the minimum is set to 1 in Calculator.xml, enemies will ignore you in Maddening. You'll also need those skills' [`ActOperations="=;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) & have the max [Function](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Math-Functions) & the number 1 in `ActValues` . |
| SimpleHitCommand                 | 命中率         | :white_check_mark: 3, 7, 12<br>:x: | Maddening mode enemies will attack if the minimum in Calculator.xml is 1. |
| SimpleCriticalCommand            | 必殺率         | :white_check_mark: 3, 7, 12<br>:x: | [`ActOperations="-;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) doesn't affect Command? |
| DamageCommand                    | ダメージ        | :white_check_mark: 11-12<br>:x: | Name on its own affects damage taken. Name with `相手の` prefix, `相手のダメージ`, affects damage dealt. |
| HealCommand                      | 回復          | :white_check_mark: 12<br>:x: |
| BattleTimesCommand               | 手番回数        | :white_check_mark: 3-6, 11-13, 15<br>:x: 1, 2 |
| TotalOrderCommand                | 総手番回数       | :white_check_mark: 6-7, 11-12<br>:x: |
| TotalActionCommand               | 総行動回数       | :white_check_mark: 7, 11<br>:x: |
| TotalAttackCommand               | 総攻撃回数       | :white_check_mark: 11-12<br>:x: |
| TotalDamageCommand               | 総ダメージ       | :white_check_mark:<br>:x: |
| TotalResultCommand               | 総攻撃結果       | :white_check_mark: 12, 18<br>:x: |
| TemporaryCommand                 | 一時変数        | :white_check_mark: 8, 12, 18<br>:x: |
| GainExpCommand                   | 取得経験        | :white_check_mark: 17<br>:x: |
| GainGoldCommand                  | 取得ゴールド      | :white_check_mark:<br>:x: |
| DropItemRatioCommand             | アイテム落下率     | :white_check_mark:<br>:x: |
| PickupItemCommand                | 拾得アイテム      | :white_check_mark: 16-17<br>:x: |
| ActionCountCommand               | 行動回数        | :white_check_mark: 3, 5-6, 11<br>:x: |
| AttackCountCommand               | 攻撃回数        | :white_check_mark: 3, 5-7, 11<br>:x: |
| BlowRatioCommand                 | 吹き飛ばし率      | :white_check_mark: 3<br>:x: | Always set to 100 in vanilla, but can be changed. |
| BlowDistanceCommand              | 吹き飛ばし距離     | :white_check_mark: 3, 10<br>:x: | All that is required is that SimplePower is at least 1. `相手のダメージ` can be 0. If edited, can be inflicted even if unit misses. |
| UnitPersonCommand                | 個人判定        | :white_check_mark: 3, 20, 27<br>:x: |
| UnitJobCommand                   | 兵種判定        | :white_check_mark: 24<br>:x: |
| UnitGodCommand                   | 紋章士判定       | :white_check_mark:<br>:x: |
| UnitSkillCommand                 | スキル所持       | :white_check_mark: 0, 3-6, 8-12, 15, 18-19, 24, 27<br>:x: 20-22 | There may be a limit to how much you can repeat this in any `Condition` field. If you need to repeat this just have this command check for a dummy skill instead. Can't check during battle for skills self or other gain during battle. |
| ExpBattleGiveCountCommand        | 与戦闘経験累積数    | :white_check_mark:<br>:x: |
| ExpDestroyCountCommand           | 撃破経験累積数     | :white_check_mark:<br>:x: |
| ExpRodCountCommand               | 杖経験取累積数     | :white_check_mark:<br>:x: |
| ExpInterferenceCountCommand      | 妨害杖経験累積数    | :white_check_mark:<br>:x: |
| ExpDanceCountCommand             | 踊り経験累積数     | :white_check_mark:<br>:x: |
| ReciveAttackCountCommand         | 被攻撃累積数      | :white_check_mark: 7<br>:x: |
| BattleLastTargetCommand          | 最終戦闘相手      | :white_check_mark: 3<br>:x: | Only checks if regular attack was dealt, does not include engage attacks or chain attacks even if those [`Flag`s](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) were set. |
| EngageCountCommand               | エンゲージカウント   | :white_check_mark: 18, 27<br>:x: |
| EngageCountLimitCommand          | エンゲージカウント限界 | :white_check_mark: 18, 27<br>:x: |
| BattleDeadCommand                | 死亡          | :white_check_mark:<br>:x: |
| BattleAliveCommand               | 生存          | :white_check_mark: 17-18<br>:x: |
| BattleReviveCommand              | 復活          | :white_check_mark:<br>:x: |
| ItemKindSwordCommand             | 剣           | :white_check_mark: 3, 8, 10-11<br>:x: |
| ItemKindLanceCommand             | 槍           | :white_check_mark: 3<br>:x: |
| ItemKindAxeCommand               | 斧           | :white_check_mark: 3<br>:x: |
| ItemKindBowCommand               | 弓           | :white_check_mark: 3<br>:x: |
| ItemKindDaggerCommand            | 短剣          | :white_check_mark: 3, 11<br>:x: |
| ItemKindMagicCommand             | 魔道書         | :white_check_mark: 3-5, 10-11<br>:x: |
| ItemKindRodCommand               | 杖           | :white_check_mark: 3-4, 12<br>:x: |
| ItemKindFistCommand              | 拳           | :white_check_mark: 3<br>:x: |
| ItemKindSpecialCommand           | 特殊          | :white_check_mark: 3<br>:x: |
| RodTypeBasicCommand              | 基本杖         | :white_check_mark:<br>:x: |
| RodTypeHealCommand               | 回復杖         | :white_check_mark:<br>:x: |
| RodTypeInterferenceCommand       | 妨害杖         | :white_check_mark: 3<br>:x: |
| DifficultyCommand                | 難易度         | :white_check_mark:<br>:x: |
| DifficultyNormalCommand          | ノーマル        | :white_check_mark:<br>:x: |
| DifficultyHardCommand            | ハード         | :white_check_mark:<br>:x: |
| DifficultyLunaticCommand         | ルナティック      | :white_check_mark:<br>:x: |
| GameModeCommand                  | ゲームモード         | :white_check_mark:<br>:x: |
| GameModeCasualCommand            | カジュアル       | :white_check_mark:<br>:x: |
| GameModeClassicCommand           | クラシック       | :white_check_mark:<br>:x: |
| Force1stCommand                  | １軍          | :white_check_mark: 0, 3<br>:x: |
| Force2ndCommand                  | ２軍          | :white_check_mark: 0<br>:x: |
| Force3rdCommand                  | ３軍          | :white_check_mark:<br>:x: |
| GoodCommand                      | 有利          | :white_check_mark: 3, 5, 11<br>:x: |
| BadCommand                       | 不利          | :white_check_mark: 3, 5, 11<br>:x: |
| JobRankLowCommand                | 下級職         | :white_check_mark:<br>:x: |
| JobRankHighCommand               | 上級職         | :white_check_mark: 5<br>:x: |
| GenderMaleCommand                | 男性          | :white_check_mark: 3, 20<br>:x: |
| GenderFemaleCommand              | 女性          | :white_check_mark: 3, 20<br>:x: |
| WeaponLevelSCommand              | Ｓ           | :white_check_mark:<br>:x: |
| WeaponLevelACommand              | Ａ           | :white_check_mark:<br>:x: |
| WeaponLevelBCommand              | Ｂ           | :white_check_mark:<br>:x: |
| WeaponLevelCCommand              | Ｃ           | :white_check_mark:<br>:x: |
| WeaponLevelDCommand              | Ｄ           | :white_check_mark:<br>:x: |
| PhaseCurrentCommand              | 自軍          | :white_check_mark:<br>:x: |
| PhaseOtherCommand                | 他軍          | :white_check_mark:<br>:x: |
| BattleSideOffenseCommand         | 攻め          | :white_check_mark:<br>:x: |
| BattleSideDefenseCommand         | 受け          | :white_check_mark: 19<br>:x: |
| BattleSideChainOffenseCommand    | 援護          | :white_check_mark: 7, 12<br>:x: |
| BattleSideChainDefenseCommand    | 救援          | :white_check_mark:<br>:x: |
| PersonIndexCommand               | 個人          | :white_check_mark:<br>:x: |
| JobIndexCommand                  | 兵種          | :white_check_mark:<br>:x: |
| ItemIndexCommand                 | アイテム        | :white_check_mark:<br>:x: |
| PhysicalAttributeCommand         | 物理属性        | :white_check_mark: 3, 8, 12<br>:x: |
| MagicAttributeCommand            | 魔法属性        | :white_check_mark: 3, 8, 12<br>:x: |
| WalkAttributeCommand             | 歩行属性        | :white_check_mark:<br>:x: |
| HorseAttributeCommand            | 騎馬属性        | :white_check_mark:<br>:x: |
| HeavyAttributeCommand            | 重装属性        | :white_check_mark:<br>:x: |
| FlyAttributeCommand              | 飛行属性        | :white_check_mark:<br>:x: |
| DragonAttributeCommand           | 竜族属性        | :white_check_mark:<br>:x: |
| EvilAttributeCommand             | 邪竜属性        | :white_check_mark:<br>:x: |
| MorphAttributeCommand            | 異形属性        | :white_check_mark:<br>:x: |
| NoneAttributeCommand             | 無属性         | :white_check_mark:<br>:x: |
| FireAttributeCommand             | 炎属性         | :white_check_mark: 11<br>:x: |
| ThunderAttributeCommand          | 雷属性         | :white_check_mark: 11<br>:x: |
| WindAttributeCommand             | 風属性         | :white_check_mark: 11<br>:x: |
| IceAttributeCommand              | 氷属性         | :white_check_mark:<br>:x: |
| LightAttributeCommand            | 光属性         | :white_check_mark:<br>:x: |
| DarkAttributeCommand             | 闇属性         | :white_check_mark:<br>:x: |
| SkillIndexCommand                | スキル         | :white_check_mark:<br>:x: |
| MoveCostCommand                  | 移動コスト       | :white_check_mark: 2<br>:x: |
| VsyncCommand                     | vsync         | :white_check_mark:<br>:x: |
| TurnCommand                      | ターン          | :white_check_mark: 0, 27<br>:x: |

### UnitStatus
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) 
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

## Noteworthy Skills
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The following are a list of noteworthy skills that the game uses in Engage attacks, status application, etc. 

### Engage Attacks
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) `SID_エンゲージ技_汎用設定` | Generic Engage Attack Settings<br>
Sets the following default values for engage attacks:
|||
|-|-|
| Hit Rate: | 100% |
| Crit Rate: | 0% |
| Moves (Number of rounds): | 1 |
| Attacks per round (for engage multi-hits): | 1 |
| Actions (Number of attacks per attack i.e. brave): | 1 |
| Opponent Moves (Counters): | 0 |

### Not Dummy Skills
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) All? of these skills appear to be dummy skills but are actually not. The game searches for the string within `SID` to execute their function somewhere else.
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
| SID_大好物 | Favorite Food | Allows unit to gain full Engage Charge after unit consumes item. May only work if Meal's Item.xml `UseType="2"`. |
| SID_竜石装備 | SID_Dragon Stone Equipment | This skill must be set in Job.xml `Skills` so units can use Dragonstones. |
| SID_弾丸装備 | SID_Bullet Equipment | This skill must be set in Job.xml `Skills` so units can use Cannonballs. |
| SID_契約 | Contract | Allows unit to use Contract, gained when engaged with Emblem Veronica. |
| SID_エンチャント | SID_Enchant | Allows unit to use Weapon/Item Surge. Enchanter skill.|
| SID_輸送隊 | Convoy | Allows unit to access Convoy. Enchanter skill. |
| SID_追加アイテム1 | SID_Additional Item 1 | Set in Item.xml `EquipSids` of Dragonstones & Nel's Fell Xenologue's dragon breaths. |
| SID_三級長_アラドヴァル | SID_Third-Grade Leader_Aradval | Set in Item.xml in the `EquipSids` of Areadbhar. |

## To Do List/Need Testing
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Will fill this list out eventually, but things that require testing or research are currently marked as such. 

Identifying terminology:

|||
|-|-|
| **Needs research**| The specific changes, or full extent of changes, made by a certain value are unknown. |
| **Needs testing** | The specific changes made by a certain value are generally understood, but require further testing to be confirmed. |

### XML Symbols
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Certain special symbols are not translated when viewing the raw text of an XML document. This is not an issue if you are using EngageXml to view the files in an xlsx document. 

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

### Basic Terminology
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The following are **brief** descriptions of basic terminology/concepts that you should understand to take full advantage of the skills document.

**Boolean** - A data type in programming that can only be true or false. 

**Int** - Short for integer. A data type that represents a whole number. Positive or negative. Not to be confused with the int() function, which returns a whole integer from its inputs.

**Operand** - Any value/variable that is manipulated by an operator. 

### Operators
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) There are various operators you can use in conditions and/or skill functions.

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

### Common Math Functions
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Here are some very basic explanations of common math commands you may see or are usable in the skills file. Mainly for people who are familiar with the mathematical concepts, but not with the programming terminology. If you don’t understand any of them, look for resources online. 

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

### Common Skill Data Types
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) The following are the (thus far undefined) data types that you’ll run into in the skills file. These are the data-types defined found in the header table at the top of the file.

PublicFile -<br>
PublicString - I may not bother defining these there’s not much point.

**String** - A data type that represents a sequence of characters, typically enclosed with `""`. Often used for names and other values that need to be represented with text. 

**String []</strong> - An array data type that can hold multiple strings. Each string must end in `;`.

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

### Skill Command Translations
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Provided by Araragi [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

## Credits
[Back to Fields.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Fields) Portions of this page was written with information from community documentation [found here.](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd)

Originally authored by Draz, the original credits have been appended here. Some contributors from this document may not be properly credited and are encouraged to add their names and contributions to these credits if desired.

### Community Documentation Credits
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