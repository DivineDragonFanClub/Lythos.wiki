# Skill.xml

This page is a work in progress.

While this page contains unique info, there may be things that could be added to this page somewhere within the server messages of the [Fire Emblem Divorce Discord server](https://discord.gg/aP6xWBvCtQ) or the [old Discord server.](https://discord.gg/5ANBhPS) Please look at all resources & test things yourself first before asking questions in the [Fire Emblem Divorce Discord server.](https://discord.gg/aP6xWBvCtQ)

A breakdown of Skill.xml and relevant enums for fields. Much of the info here is tried & tested but you may run into mistakes, things that haven't been reported or not 100% accurate.

If you do run into these things, we highly encourage you to edit the page!

## Blank Skill Line
A blank skill line for simple copy and pasting with default values from RutileMarmot/Hydra.

```
<Param Out="" Sid="SID_Skill" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
```

You can use this skill & edit as you follow along or you copy a similar skill to the one you have in mind & edit it so that it works the way you want it to.

When you're adding new skills & they don't need to be anywhere else, to make it work with [Draconic Vibe Crystal: Runtime Randomizer + More,](https://gamebanana.com/mods/502630) make sure to put them to at the end of Skill.xml so the plugin can detect emblem stat bonuses properly. Skills should not be added in between Eirika's twin skills or Edelgard emblem gambits. New skills/Items are required to have a valid MSID/MIID and not be hidden to be in the randomization pool. The plugin should indicate any bad skills/items when randomizing.

## Fields

| Group | Fields | 
|-------|--------|
| Naming | `SID` - A unique ID to identify and assign skills.`Name` - A Message ID to give the skill a name that will be displayed on UI. If you want your `IconLabel` to pop up during activation, this is required! Time Crystal & just the [Battle Info Command Window](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/216994/), (not the Action Command Window) use this string.<br><br>`Help` - A Message ID to give the skill help text displayed to describe the skill's effects.<br><br>`CommandName` - A Message ID to give the skill a name in the Action Command Window (alongside Wait, Engage, etc) during battle.<br><br>`CommandHelp` - A Message ID to give the skill a brief description in the Action Command Window.<br><br>`CommandWarning` - A Message ID to give a notification when a command is selected and cannot be activated. Used for Hector's Piercing Glare. Only works with `Timing` 22 & 24.<br><br>[Click here to see how you get `Name`, `Help`, `CommandName`, `CommandHelp`, `CommandWarning` to show ingame.](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) |
| Grouping | `RootCommandSid` - The root command of a skill. Used for Corrin/Camilla's Dragon Veins. You select this skill command to access other skill commands. Mostly a dummy skill. This skill will not show in the command menu if unit does not have the sub commands. Only works with `Timing` 21-23. Cannot have a `RootCommandSid` within a `RootCommandSid`. |
| Icons | [`IconKind`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconKind) & [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)<br><br>`IconBmap` - The icon used on the battle map on the bottom right of the tile the map character model is on. The game just uses the pictures labeled as Effect Icons located [here](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) as `IconBmap`'s, but anything can be used as an `IconBmap`. As long as you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites). |
| Basic [Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Enums) | `Priority` - Skills with higher priorities take precedent over skills with lower priority. Used for upgrading skills such as Vantage to Vantage+. Leave at `0` if skill does not have an upgrade. Skills like Speedtaker and Level Boost that swap out sub-skills to increase in power work by being next to each other and in ascending priority order on the Skill XML. In addition, there is a special priority system starting at 100 that is used by Veronica's book of worlds which allows skills to stack on top of each other instead of overriding the previous one. <br><br>[`Layer`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Layer) [`Order`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Order)<br><br>[`Cycle`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle) & [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life)<br><br>[`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) [`Frequency`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Frequency) [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) |
| [Conditionals](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Conditionals) | `Condition` - What needs to be fulfilled in order for the skill to take effect. The game doesn't accept `Condition`s like these, maybe because the game can't check if two different Skill acts added together are greater than something? `(技 + 幸運) &gt;= 50` |
| ActAttributes | `ActNames` - What parameter about the skill/unit/enemy/etc will be modified by the skill. Each `ActName` is separated by a semicolon.<br><br>[`ActOperations`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - What operation will be done to `ActNames`. Separated by a semicolon.<br><br>`ActValues` - The value by which `ActNames` are modified by with respect to `ActOperations`. |
| Arounds | [`AroundCenter`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundCenter) [`AroundTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundTarget)<br><br>`AroundCondition` - Same as `Condition` but for an area around the `AroundCenter`.<br><br>`AroundName` - Same as `ActNames` but for an area around the `AroundCenter`.<br><br>[`AroundOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - Same as `ActOperation` but for an area around the `AroundCenter`.<br><br>`AroundValue` - Same as `ActValues` but for an area around the `AroundCenter`. |
| Gives/SID Manipulation | [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget)<br><br>`GiveCondition` - Conditions that must be fulfilled for `GiveTarget` to receive `GiveSids`.<br><br>`GiveSids` - The SIDs that will be given to `GiveTarget`.<br><br>`RemoveSids` - The SIDs that will be removed from `GiveTarget`. `Timing="20"` skills may not be able to be removed if inserted here.<br><br>`SyncConditions` - Conditions required to be met for `SyncSids` to be received by a unit. If invalid &/or written incorrectly, the game will automatically sync the skill. Can't use &#124;&#124; or &amp;amp;&amp;amp; most of the time?<br><br>`SyncSids` - The SIDs that will be synced to a unit. Usually done in favor of `GiveSids` for Engage Attack bonuses. Can't sync to the same SID more than once.<br><br>`RebirthSid` - Unknown.<br><br>`EngageSid` - Allows skills to be upgraded when engaging with an Emblem. Unknown how it fully works but is used to upgrade Eirika/Ephraim's Brace skills into Eclipse Brace.<br><br>`ChangeSids` - Allows skills to switch between other ones. Primarily used for Eirika and her skills. Whatever skill is written first left to right is the skill units will start with. |
| [Class Skill Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#class-skill-attributes) | `CooperationSkill` `HorseSkill` `CovertSkill` `HeavySkill` `FlySkill` `MagicSkill` `PranaSkill` `DragonSkill` |
| Range Attributes | `AttackRange` - The attack range of Area of Effect skills. Defined in Range.xml.<br><br>`OverlapRange` - Range used for skills that overlap with terrain. The terrain set is defined in `OverlapTerrain`.<br><br>`OverlapTerrain` - Terrain that is set in the `OverlapRange`. Defined in Terrain.xml.<br><br>`ZocRange` - The range of the skill's Zone of Control.<br><br>[`ZocType`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ZocType) |
| Work Attributes | [`Work`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Work)<br><br>[`WorkOperation`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) - The mathmatical operation done on `Work`.<br><br>`WorkValue` - The value that the `WorkOperation` will be done to `Work`. |
| Misc. Attributes | `Power` - Effects not fully understood, some skills have this set to a value. Such skills are usually Engage Attacks.<br><br>`Rewarp` - The number of spaces a unit can warp. Used for Warp Ragnarok.<br><br>`Removable` - The number of spaces a unit can move. Used for Canter.<br><br>`VisionCount` - The number of doubles spawned. Used for Call Doubles.<br><br>`Cost` - The amount of Engage turn spent to use this skill. Used for the Combat Arts of Edelgard, Dimitri and Claude. |
| Movement Attributes | `MoveSelf` - The number of spaces a unit will move when using this skill. Used in Advance and Swap. Can allow self to move through walls. When integer is over 0, Smash effect is disabled.<br><br>`MoveTarget` - The number of spaces a target unit will move when using this skill. Used in Reposition. Can't allow target to move through walls. When integer doesn't equal 0, Smash effect is disabled.<br><br>When `MoveSelf` & `MoveTarget` don't equal 0, the values likely only apply during `Timing` 21 & 22.|
| Secondary Range Attributes | [`RangeTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#RangeTarget)<br><br>`RangeI` - The inner range of effect of the skill. `0` means it starts at the same tile as the target unit.<br><br>`RangeO` - The outer range of effect of the skill.<br><br>`RangeAdd` - Extends the range of `RangeTarget` by this many spaces.<br><br>`RangeExtend` - Extends the area of effect for `RangeTarget` by this many spaces. |
| Efficacy Attributes | [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) [`Efficacy`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Efficacy)<br><br>`EfficacyValue` - The damage multiplier caused by this skill to `Efficacy` type. Commonly `3` for most effectiveness skills.<br><br>`EfficacyIgnore` - Ignores effectiveness damage from this value. |
| Bads | [`BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadState) & [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore) |
| Weapon Selection | [`WeaponProhibit`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#WeaponProhibit) |
| [`Stat Enhancements`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements) | `EnhanceLevel` - Increases the effective level of the unit. Used in Roy's Rise Up skill. `EnhanceLevel` can't be a negative integer, despite it's `Min="-40"`.<br><br>[`EnhanceValue.Stat`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements)<br><br>`EnhanceLevel` & `EnhanceValue.Stat` don't need `Timing="1"` if `"Cycle=1"`. |
| Weapon Level Requirements | `WeaponLevel.Weapon` - Increases the weapon level of `Weapon`. Used in Micaiah's Cleric skill. Any integer above 1 will only work if skill is 1st generation, cannot be given or synced to.<br><br>`WeaponLevel.Weapon="1"` = D<br>`WeaponLevel.Weapon="2"` = C<br>`WeaponLevel.Weapon="3"` = B<br>`WeaponLevel.Weapon="4"` = A<br>`WeaponLevel.Weapon="5"` = S |
| Leftover Attributes | `EquipIids` - Forces the equipment of a certain `IID`. Used commonly in some Engage Attacks such as Warp Ragnarok and Summon Heroes.<br><br>[`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Effect)<br><br>`InheritanceCost` - The SP required to inherit the skill from an Emblem.<br><br>`InheritanceSort` - The position of a skill in the inheritance list. Lower values are higher on the list. |
| Important Default Attacks | [Engage Attacks](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#EngageAttacks) |
| [To-Do List/Needs Testing](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#To-Do-ListNeed-Testing) | |
| [Miscellaneous](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Miscellaneous) | [XML Symbols](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#XML-Symbols) [Basic Terminology](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Basic-Terminology) [Operators](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operators) [Common Math Functions](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Math-Functions) [Common Skill Data Types](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Skill-Data-Types) [Skill Command Translations](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Command-Translations) [Credits](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Credits) |

## Enums
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Various enums for fields. Not all enums are presented here as they are relevant to other xml datas in addition to Skill. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

### IconKind
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) The type of icon, the default value is `0`. Used for effectiveness at a value of `1`.
```csharp 
public enum IconKinds {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | [These](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211076/) [pictures](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211077/). |
| 1 | Efficacy | [The pictures labeled as Effectiveness Balloons.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) |
| 2 | Category | Unknown & unused. |

### IconLabel
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) The icon the skill will use. Icons are automatically assigned by `SID` but this field can give a skill a different icon. Anything can be used as `IconLabel`, as long as its `IconKind="0"` and you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites).

### Layer
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Unknown & Unused.
| Value | Term | Description |
|-------|------|-------------|
| 1 | A |  |
| 2 | B |  |
| 4 | C |  |
| 8 | D |  |

### Order
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) When the skill will do its effects. Higher order means it will take priority over other effects. For example, Unit A attacks Unit B. Unit A has a skill to increase damage by 3 and Unit B has a skill that halves damage. If A's skill has a higher order than B, then the damage gained by the skill will NOT be halved.<br><br>The skills below have an `Order` that isn't 0.

| Value | Skills Used |
|-------|--------|
| -10 | Quick Riposte, Pincer Attack |
| 10 | Poison Strike, Savage Blow, Seal (Stat), Spirit Strike, Speedtaker, Draconic Hex, Dreadful Aura, Attuned, Diffuse Healer(2), Battlewise, Flickering Flower, Flame/Poison Gambit, Raging Storm, Fallen Star, Adaptability, Level Boost, Soar[Dragon], Friendly Boost |
| 30 | Book of Worlds, Decisive Strike |
| 50 | (No Follow-up) |
| 60 | Brute Force |
| 65 | Staff Mastery, Healtouch |
| 70 | Merciless, Golden Lotus |
| 75 | Healing Light, Diffuse Healer(1) |
| 85 | Lethality |
| 90 | Bane |
| 92 | Hold Out, Shield Gambit |
| 93 | Holy Stance, Unholy Stance, Reflect Phys.(Enchanter), Reflect Magic(Enchanter), Survival(Enchanter) |
| 95 | Bond Breaker |
| 99 | Pair Up, Mercy, Fallen Star(Effect) |
| 100 | Solar Brace, Eclipse Brace, Sol, Back At You |

### Life
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) How long a skill last in accordance to its `Cycle`.

### Cycle
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) When the skill is advanced in its `Life`. Tied to `Life`, **needs research.** Determines when a skill expiration counter (starts at 0) should go +1. When this counter reaches the value determined in `Life`, the skill expires.
E.g., `Cycle=”7” Life=”4”` means that a skill will expire after the unit with the skill initiated four battles. Try adding +1 to `Life` if the skill isn't working the way the you want it to.
```
public enum Cycles {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | If `Condition` is fulfilled, skill is also active outside of chapters/skirmishes. |
| 1 | Map | Refers to the duration of a chapter. |
| 2 | PhaseBefore | Counter goes up at the beginning of turn. |
| 3 | PhaseAfter | Counter goes up at the end of turn. Is there a significant difference between `Cycle="2"` & `Cycle="3"`? |
| 4 | Fixed | Refers to when a unit finishes its action. Skill is removed at the start of the next phase. |
| 5 | Engaged | Used in Attuned. Counts engage durations. |
| 6 | Battled | Counter goes up after every battle of the unit (unclear, needs research). Staves cannot remove a `Life` of skills with this `Cycle`.  |
| 7 | BattledOf | Counter goes up after a battle the unit initiated. Staves cannot remove a `Life` of skills with this `Cycle`. |
| 8 | BattledDf | Counter goes up after a battle the foe initiated. |

### Timing
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) When the skill activates or is in effect. [What is `Order`, `Action`, & `Attack`?](https://github.com/DivineDragonFanClub/Lythos/wiki/The-Art-of-Battle-%E2%80%90-Skills-and-Combat)<br>

```csharp 
public enum Timings {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Unknown/**Needs Testing** (Likely does nothing). | :white_check_mark:<br>:x: | :white_check_mark:<br>:x: | :white_check_mark:<br>:x: |
| 1 | Always | Skill is always active. Used in skills that affect [`EnhanceValue.Stat`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements), skills that sync to skills that affect [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore) & Wind God. It doesn't seem `Timing="1"` is neccessary for those type of skills to work. |
| 2 | BattleBefore | Skill can activate before battle calculations are taken into effect, and specifically used for Attack Speed related skills, such as Air Raid, Chaos Style, and the enemy-only Darting Blow and Darting Stance. |
| 3 | BattleDetail | Skill can activate just before battle calculations are done for the pre-battle information screen. Used for many skills, including Fairy-Tale Folk, Fair Fight, Share Spoils, etc. |
| 4 | BattleInvoke | **Needs testing.** Used in Hold Out, World Tree, Divine Speed, Echo, Let Fly & Great Sacrifice. |
| 5 | BattleStart | Activates at the start of battle, typically for checks used during damage calculations. Used in Merciless. Very similar to `Timing="3"`, except when there is a skill icon attached, the icon will also fully show for the duration of the combat animation. A maximum of 9 of these skill icons can be on screen for both units on blue or red team. If [`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand) doesn't equal 2, [`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) can't equal 2.|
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
| 18 | BattleAfter | Usually used for skills that have after battle effects like Draconic Hex, Dreadful Aura, and Savage Blow. |
| 19 | Around | Skill activates when condition occurs around the unit. Used in skills such as ‘Get Behind Me’. If you want to make a skill like Speedtaker using this `Timing`, you have to give a near copy of this skill, (it still needs a different `SID`) & the stat buff for each copy. The skill can trigger up to 6 times in a phase. |
| 20 | Support | Skill is active constantly (assuming conditions are fulfilled), providing support to nearby allies. Used in skills such as ‘Mentorship’. A maximum of 11 Skill Effect Icons can be shown for units on blue team & 6 for other units? The game will prioritize showing skill icons that are located higher in the Skill.xml file, if you go over 11 Skill Effect icons for blue units & 6 for others. Cannot give a skill with a `Timing` of 20 or over. In order for a Skill Effect Icon to show up on the top left, a skill with `Timing="20"` has to have a skill in its `GiveSids`. The skill given can be a skill that does nothing. |
| 21 | BattleCommand | Skill is activated when using a specific command menu selection that affects combat. Typically for combat art skills and gambits. Used in skills such as ‘Echo’, ‘Flame Gambit’ and ‘Run Through’. If you want to give skills that last more than a battle, you need the skill within the `GiveSids` of the `Timing="21"` skill to be the skill that gives the skill that lasts more than just a battle. |
| 22 | ActionCommand | Skill is activated when using a specific command menu selection that forces the unit to commit an action. Typically for movement/reposition skills. Used in skills such as Swap, Shove and Pivot. When `Target` of skill doesn't equal 1 or 2, the skill can be used against anyone & the battle forecast will show the combat forecast against that unit, but they don't actually fight. You can't disable this through XML edits but you can make the skill so that the forecast doesn't show them fighting each other. This is through giving the unit themselves a skill that affects the battle forecast. This seems to be the only type of skill that can be given to self using this `Timing`. |
| 23 | OverlapCommand | **Needs testing.** Skill is activated when using a specific command menu selection that affects nearby tiles. Used in Corrin/Camilla’s Dragon Veins. Likely can't give skills using this `Timing`. |
| 24 | SupportCommand | Skills with this `Timing` must have their `Target="2"` in order to work. Skill is activated when using a specific command menu selection that affects the unit or nearby allies. Used in Byleth’s ‘Instruct’ skills and ‘Shield Gambit’. |
| 25 | FixedNone | **Needs testing.** Skill is activated after the unit waits without attacking or using an item. Used in ‘Lifesphere’ and Alfred’s ‘Self-Improver’. Making `Target="2` can also be used to allow the unit to give skills to themselves. Syncing to a skill with the Reactable [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) disables skill from triggering. |
| 26 | FixedDone | Skill activates after unit acts or waits only on their own phase, and conditions are filled. Used in ‘Quality Time’, ‘Groundswell’ and ‘Lost & Found’ |
| 27 | PhaseStart | Activates skill at the start of the unit's turn only during their own phase. Used in ‘Curious Dance’ and ‘Fell Spirit’. Can't `GiveSids` if [`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) doesn't equal 1. (A crash seems to occur when starting maps when setting `スキル確率( 幸運 )` in `Condition=""`. Potentially use `GiveCondition=""` as a workaround?) |

### Target
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Who the skill will affect. Relative to the skill owner.
```csharp 
public enum Targets {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | Target | Likely self-target. |
| 1 | Enemy | Targets an enemy. |
| 2 | Friend | Targets an ally. |
| 3 | Destroy | Targets destructible terrain. See Ike’s Demolish. |
| 4 | Pierce | Targets a line of enemies. See Sigurd’s Override. |
| 5 | Range | Targets enemies at range. See Corrin’s Torrential Roar, Soren’s Cataclysm. |
| 6 | Around | Targets the space around the skill user. See Camilla’s Dark Inferno. |
| 7 | Overlap | Targets the space the skill user is currently on. See Corrin’s Dragon Vein for most movement types. |

### Frequency
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Used exclusively on Camilla’s Dragon type bonus Soar?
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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Skill may require a certain side to initiate action to activate.
```csharp 
public enum Stands {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who initiates action. |
| 1 | Offense | Skill activates if unit initiates action. |
| 2 | Defense | Skill activates if foe initiates action. |

### Action
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Skill's activation may be dependent on who is acting.
```csharp 
public enum Actions {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who is acting. |
| 1 | Offense | Skill activates during unit's action. |
| 2 | Defense | Skill activates during foe's action. |

### Conditionals
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) The condition field is the second most important/complicated attribute type a skill can have. It determines the conditions required for the skill to activate, if any. If the logical expression listed in the condition field is TRUE (fulfilled), the skill will be able to activate.<br>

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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) If editing Skill.xml, ignore Value.
```csharp
	public enum Operations
```
| Value | Term | Skill.xml Symbol |
|-------|------|------------------|
| 0 | None |  |
| 1 | Equal | = |
| 2 | Add | + |
| 3 | Sub | - |
| 4 | Mul | * |
| 5 | Div | / |

### AroundCenter
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) [s8] Defines the center of the skill’s area of effect (AOE), of where `AroundName`, `AroundOperation` and `AroundValue` will occur.
```csharp 
public enum AroundCenters {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | There is no AOE center. (Set for non-aoe skills) |
| 1 | Self | AOE centered around the unit. |
| 2 | Target | AOE centered around the enemy. |
| 3 | Link | AOE centered around linked unit. See Attuned. |

### AroundTarget
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) [s8] Defines the target of skill’s area of effect (AOE)
```csharp 
public enum AroundTargets {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | AOE affects no one. (Set for non-aoe skills). |
| 1 | Friend | AOE only affects allied units. |
| 2 | Enemy | AOE only affects enemy units. |
| 3 | Both | AOE affects all units within range. |

### GiveTarget
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) The target of the `GiveConditions` and `GiveSids`.
```csharp 
public enum GiveTargets {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Usually follows whatever the [`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target) of the skill is, if [`Target="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target), then the skill[s] within `GiveSids` are given to enemies, etc... |
| 1 | Self | Skill is given to the current unit. |
| 2 | Chain | Skill is given to units participating in user’s combat via chain attack. Used exclusively in ‘All for One [Dragon]’. |
| 3 | Around | **Needs testing.** Gives skill to target (can be self), and those around target. Used in ‘Dreadful Aura’, ‘Attuned’ and ‘Racket of Solm’. |
| 4 | Dance | **Needs testing.** Gives skill to target if target is the recipient of a dance. Used exclusively in ‘Special Dance’. |

### Class Skill Attributes
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml)
Class Skill Attributes
Skills defined under these attributes will overwrite the parent skill, dependent on the unit type (battle style). This generally applies to Engage skills and Engage attacks, though Dragon Veins are an example outside this general situation (though they are both Sync skills). Likely only works in first generation skills, not skills that are synced or given.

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

### ZocType
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) The enum that determines what happens in `ZocRange`.
```csharp 
public enum Zocs {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | CostMin | Movement cost through the zone of control is reduced to 1. (See Clear the Way).  |
| 2 | CostMax | Unsure if this sets the zone of control to have movement costs be an absurdly high value of say 100, or something else. |
| 3 | NotMove | Prevents enemies moving to the spaces of the zone of control. See Piercing Gaze. |

### Work
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) This value determines what will be done by `WorkOperation` and `WorkValue`.
```csharp 
public enum Works {}
```

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | ItemHealScale | Modifies healing done by items **(or skills? Needs Testing).** Used exclusively in Celine’s ‘Gentle Flower’. |
| 2 | JobGrowChange | Modifies growth rates given by the unit's class. Used exclusively in Jean’s ‘Expertise’. |
| 3 | TotalGrowChange | Modifies either personal growth rates or combined personal+class growth rates (super likely to be the latter but requires research for confirmation). Used exclusively in Tiki’s ‘Starsphere’. |

### RangeTarget
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) The weapon `Kind` that will be targeted by `RangeAdd` and `RangeExtend`. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) A value used to determine various effects, uses and properties of skills. Typos in flag names such as `OnlyRecvoerRod` are intentional and are representative of what is obtained from the game itself. Flags can be combined.
```csharp 
public enum Flags : long {}
```

| Value | Term | Description |
|-------|------|-------------|
| 1 | Invisible | When this flag is set, the skill will not show its icon, name or display visually upon activation. Normally skills display at the moment of activation (a pop-up alongside an action), or a persistent visual indicator (such as the Normal mode specific Hit/Avo -X skills). Many skills with multiple components use this flag so popups do not appear after each sub-skill’s condition is satisfied. Sometimes this doesn't stop the skill from showing it's icon, in order to stop that fully, check the [`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Effect) section. |
| 2 | EngageAttack | **Needs research.** This flag is set for all Engage Attacks, as well as the generic エンゲージ技_汎用設定 parameter skill for Engage Attacks. …and also each Book’s effects for Book of Worlds I - V, which needs more research. Beyond telling the game that the skill is an engage attack, it is unknown what effect this flag has. |
| 4 | EngageCharge | **Needs testing.** Appears to be used in skills that require an additional turn to activate another skill. Likely functions by having the Act part of the skill be delayed until the next (player) phase - though parameter bonuses are active from the time the skill is activated. Used in Ike’s Great Aether, and parent Book of Worlds skill (異界の力). |
| 8 | EngageLink | **Needs research.** This flag is set for the Fire Emblem’s Bond Blast. Given that it’s not present for any of the DLC Linked Engage Attacks, it’s probably something specific to Engage+. |
| 16 | EngageWait | This flag is set for Hector’s Storm’s Eye. Like EngageCharge, needs more research, but it’s probably just an Engage Attack that has no offensive phase. |
| 32 | EngageSummon | This flag is set for Veronica’s Summon Hero… and I don’t think there’s much else to say here. |
| 64 | IgnoreEngageAttacking | This flag is set to disable the skill from taking effect if an Engage Attack is currently in effect. Often used for skills that modify hit / crit / avoid values. |
| 128 | IgnoreNoEngageAttacking | This flag is set for the hidden 敵エンゲージ技ダメージ軽減 Reduce Enemy Engage Attack Damage skill (it’s a 20% damage reduction) that each Emblem grants during the Engaged state. As its name suggests, it shouldn’t activate when an Engage Attack is not in effect. |
| 256 | EnableChaining | This flag is set on skills that remain active for any Chain Attacks being performed. This is generally found on defensive skills such as Roy’s Hold Out, but there are a few cases where it is found on an offensive skill - Byleth’s Mentorship, Edelgard’s Lineage, the Hero’s Brave Assist, Chrom’s Other Half, and the チェインアタック命中率 Chain Attack Hit Up/Down effects of Chrom’s Charm (90%), Lucina’s Dragon type All For One (100%), Sombron’s Bond Breaker (30%), and Fell Nil’s Bond Breaker+ (10%). |
| 512 | EnableDestory | This flag is set for skills that can immediately destroy any destructible terrain. Basically only for Ike’s Demolish, and a few skills used by the Mage Cannoneer’s basic weapon parameters. |
| 1024 | EnableCannon | This flag is set for skills relating to the map weapons - Ballistae, Magic Artillery, and Flame Cannons - as well as any skills that are to remain active while such map weapons are used. |
| 2048 | EnableRod | This flag is set for skills that are specifically active when a staff is used. Infamous examples are Byleth’s Divine Pulse, Hortensia’s Big Personality, and the Sleipnir Rider’s World Tree. Interestingly, though Tiki’s Diving Blessing is connected to a Staff type item, only the Dragon type of this Engage Attack has this flag set (and it’s not like healing is a prerequisite, since Staff Mastery’s 妨害杖命中＋ Offensive Staff Hit+ effects still use this flag). |
| 4096 | IgnoreAlone | The function of this flag requires more research, but is set on the following skill types: the 相手の地形回避有利時０ Mystical type’s null terrain Avo bonus while using tomes, X-breaker skills, Triangle Adept, Armored and Warding Blow, Stalwart (reduce effective damage), Healing Light, Leif’s Arms Shield, お金入手_500G Gain 500G effect from Anna’s Make A Killing, Diamant’s Fair Fight, Ivy’s Single-Minded, Rosado’s Stunning Smile, Goldmary’s Disarming Sigh, Fogado’s Charmer, Lindon’s Weapon Insight, the Sniper’s No Distractions, Xander Bond Ring’s Chivalry, Ryoma Bond Ring’s Bushido, and Veronica’s Level Boost. Guessing this disables the skill if the only unit in combat is the skill holder? For example a unit with Self-Healing using Mend on themselves. |
| 8192 | IgnoreMultiAttacking | Guessing this ignores attacks that hit multiple enemies, testing would be great. ~Erin Rose |
| 16384 | IgnoreTraining | The function of this flag requires more research. Disables the skill during Arena battles in the Somniel. It is set on a variety of different skill types: Staff Mastery (and affecting both the healing and offensive staff type’s sub-effects), Roy’s Hold Out, Corrin’s Draconic Hex, many personal skills (it doesn’t affect Etie’s, DIamant’s, Zelkov’s, Kagetsu’s, Rosado’s, Goldmary’s, Panette’s Lindon’s, or Saphir’s), the Halberdier’s Pincer Attack, the Royal Knight’s Reforge, the Berserker’s Smash+, the General’s Swap, the Great Knight’s Allied Defense, the Paladin’s Pivot, the Wolf Knight’s Hobble, the Griffin Knight’s Clear The Way, the Wyvern Knight’s Air Raid, the Thief’s Pass, the Sage’s Spell Harmony, the Martial Master’s Diffuse Healer, the High Priest’s Self-Healing, the Divine Dragon’s Divine Spirit, the Fell Child’s Fell Spirit (and the enemy specific Dark Spirit for that class and Fell Monarch / Great Fell Dragon), the Sleipnir Rider’s World Tree, the Dancer’s Special Dance, Seliph Bond Ring’s Battlewise, Deirdre Bond Ring’s Renewal, Lissa Bond Ring’s Healtouch, Eliwood Bond Ring’s Draw Back, Mia Bond Ring’s Shove, Edelgard Bond Ring’s Flickering Flower, Dimitri Bond Ring’s Paraselene, Claude Bond Ring’s Wind God, Alfonse Bond Ring’s Spur Attack, the effects from Fensalir and Noatun, Tiki’s Lifesphere, Hector’s Piercing Glare and Adaptability, Camilla’s Decisive Strike, Tiki’s Breath effects, and the pseudo-Hold Out effect form the Enchanter’s Item Surge on Meals. |
| 32768 | IgnoreTraial | The function of this flag requires more research. Disables the skill during “Trial” maps such as the Tempest Trials. It is set on お金入手_500G / _1000G Gain 500G / 1000G effects from Anna’s Make A Killing (the flag is also present on Anna’s personal itself) and Leif’s Covert Quadruple Hit respectively, and Byleth’s Lost and Found. |
| 65536 | IgnoreSimulation | This flag appears to be set on skills that force 0% or 100% Hit or Crit, but not related to Engage Attacks. Most of these skills are hidden (or a given skill from items such as the Rafail Gem), though it also is set on Finn Bond Ring’s Miracle. It’s thought that these skills do not display their effect on the battle forecast, but more research is required to confirm this. I’m confirming this ~Erin Rose |
| 131072 | ExclusiveDance | This flag is set on the Dancer’s Special Dance. Its exact function needs more research. |
| 262144 | RevengeAutoEquip | This flag is set on Leif’s Adaptable. Allows automatic weapon swap while defending. Determines the best weapon using the following criteria: 1. Allows the user to counterattack, 2. Has weapon triangle advantage, or at least does not have disadvantage, 3. Deals bonus damage, 4. Has the highest combined might, hit, crit, avoid, and dodge & 5. Has the highest position in the user's inventory. |
| 524288 | SwapOrder | This flag is set on Leif’s Vantage, Lyn’s Alacrity, and Hector’s Storm’s Eye+ (the Vantage effect specifically). Needs a bit more research to confirm, but it appears to reverse the intended order of upcoming attack progression (Vantage activates at battle start, while Alacrity activates at the end of the attacking unit’s first attack). |
| 1048576 | InterruptOrder | This flag is set on Marth’s Break Defenses. The exact function needs more research; in lieu of the skill itself adding an extra combat round, is it forcing an additional combat round of the attacking unit’s before combat progression continues as expected? |
| 2097152 | ContinueBattle | This flag is currently unused, and needs more research regardless. Forces the current combat to occur again, respecting the Condition field of the skill the flag is on. Unit and foe attack again using current stats, and prevents either from dying during the “first” combat, allowing them to attack during the Continued combat even after taking a fatal blow. Skills that reference a certain attack number will not trigger again in this combat, since the attack counts are also continued from the first combat. Only one skill can Continue a battle each combat, and the rest will simply not trigger, even if they would also do something else alongside Continuing the battle. ~Erin Rose, confirmation on all of this would be nice, as these are just my findings. |
| 4194304 | ForceLateOrder | This flag is set on the スマッシュ Smash property skill (that great weapons have) and Tiki Breath skills; these all have the 追撃不可 Cannot Followup property skill. As per description, this forces the unit with this skill to always attack last in combat if the user initiates combat. For some reason, having this flag enabled in the Smash property skill causes the game to always follow the rules of the スマッシュ skill if the Smash effect is used elsewhere. You can remove this restriction by editing `SID_スマッシュ`, remove the flag and insert a skill with this flag using [`GiveTarget="1"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget) & `GiveSids`. Credits to Deklou for [finding](https://gamebanana.com/mods/488454) this. |
| 8388608 | EachSupport | This flag is set on Vander’s Alabaster Duty, Clanne’s Verdant Faith, and Framme’s Crimson Cheer. It appears to function as follows: if the unit with the flag-active skill gives another unit another skill via GiveSids, the unit giving the skill will also receive it.If one unit gives another unit a skill through GiveSids, gives skill to both units (Vander/Clanne/Framme personals) |
| 16777216 | Reactable | This flag is set on Edelgard’s Raging Storm (the trigger effect) and Houses Unite+ (the move again effect). Think of it as a Galeforce enabling flag. If a unit has a [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) 21 or 24 skill that gives a Reactable skill & a [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill with that gives different skills active at the same time, the [`Timing="26"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) skill won't give skills. |
| 33554432 | Remagicable | This flag is set on Celica’s Echo. Allows a second combat action but second action forces unit to use to use tomes. |
| 67108864 | BeforeMove | This flag is set on Roy’s Advance. This appears to allow movement prior to combat (as opposed to say the Swordmaster’s Run Through or Dimitri Bond Ring’s Paraselene). |
| 134217728 | AllowChainAttack | This flag is set on the チェインアタック許可 Can Chain Attack property skill. Pretty straightforward. |
| 268435456 | AllowChainGuard | This flag is set on the チェインガード許可 Can Chain Guard property skill. No prizes for guessing what this does. |
| 536870912 | AllowEngageGuard | This flag is set on Lucina’s Bonded Shield. As you’d expect, allows a unit to take a hit similar to Chain Guard, but with the Bonded Shield perk of taking no damage. Can activate an unlimited number of times per turn. Only active when the enemy initiates combat. If unit that has the Bonded Shield skill has the skill active but is broken, skill can't activate. If you edit the game so that you're able to be broken on player phase. Unit will not be able to access the Bonded Shield Command. Requires unit to be engaged (needs confirmation) |
| 1073741824 | ForceChainAttack | This flag is set on the 強制チェインアタック１マス / ２マス / ３マス Force Chain Attack Within 1 / 2 / 3 Spaces skills, that are associated with Chrom’s Giga Levin Sword+ (the Chain Attack effect), and Lucina’s All For One (with the 3 range being specific to Dragon type). This as expected forces all (allied) units within the defined radius to participate in a Chain Attack. |
| 2147483648 | JoinChainAttack | This flag is set on Lucina’s Dual Assist, the Divine Paralogue specific version of Robin’s Other Half, and what appears to be a pack attack skill for Phantom Wolves. This allows the unit with this flag-active skill to participate in a chain attack outside of their standard attack range (needs further testing when the Phantom Wolves arrive). Interestingly this doesn’t seem to be active on any skill or item relating to Lyn’s Doubles. |
| 4294967296 | RangeReliance | This flag is set on Corrin’s Quality Time. Unsure what the Range part implies at this stage, since Quality Time only affects directly adjacent allies, but otherwise this flag allows support (Reliance) points to be gained. |
| 8589934592 | PickupReliance | This flag is set on Byleth’s Lost and Found. Basically contains the functioning of the skill. If Lost & Found is edited to activate all the time, who the skill holder gains support points with seems to be RNG that is generated at the start of the chapter/skirmish. Resetting the chapter resets this specific set of RNG? |
| 17179869184 | MoveCostFree | This flag is set on Sigurd’s Covert type Gallop. It ignores all standard terrain movement costs (though will need a bit more research to double check if it affects otherwise impassable terrain). |
| 34359738368 | MoveEnemyPass | This flag is set on the Thief’s Pass, and like its namesake allows a unit to pass through enemies. |
| 68719476736 | ResetDisorder | This flag is set on Tiki’s Lifesphere and Qi Adept type Divine Blessing, as a means to reset negative status effects. Bizarrely it’s not used in Micaiah’s Qi Adept type Great Sacrifice… |
| 137438953472 | ItemHealAround | This flag is set on Citrinne’s Generosity. Needs more research, but appears to give the effect of a healing item to surrounding units (as defined by the RangeI and RangeO parameters).Needs research. Activates skill when unit heals with item and allies are around? Used in Citrinne’s ‘Generosity’ |
| 274877906944 | ItemHealGive | This flag is set on Etie’s Energized. Needs more research, but appears to to trigger the skill’s effect (though Energized uses a `GiveSids` parameter specifically) after using a healing item. If this skill is the start of a "skill bloodline" and a skill with the Reactable flag enabled is in `GiveSids`, it won't work unless you're beside Alear. When you're beside Alear & it activates, it can constantly give you an extra action until your HP becomes full & items that heal HP can no longer be used. You can get it to function like expected, [with something like this.](https://discord.com/channels/1081322520516493384/1261795133230153728/1361917530473496586) |
| 549755813888 | SelfHealRod | This flag is set on the High Priest’s Self-Healing, and likely enables staff users to target themselves with healing staves. |
| 1099511627776 | OnlyRecvoerRod | This flag is set on Hortensia’s Big Personality. While the description says it only affects healing staves, it also affects Warp, Rewarp & Illume. |
| 2199023255552 | DecayEnhance | This flag is set on skill effects that have a decaying stat boost or penalty, such as the effect of Pure Water, Seal X skills, and Draconic Hex. |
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
| 36028797018963968 | HauntChainAttack | If combined with EnableChaining flag, unit receives Great Aether BmapIcon. Unit cannot be selected to act or move on their own, unit cannot fight. |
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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Grants effectiveness to a certain enemy type. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

### BadIgnore
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Grants immunity to this value of `BadState`.

### BadState
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml)
This value sets status conditions if the skill is present on a unit. Some for sure & maybe all `BadState`s can be combined together?
```csharp 
public enum States {}
```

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
| 512 | Weakness | **Needs testing.** Might be purely visual? Enables a small red arrow that is placed in the bottom right of the tile the unit's map model is on. Usually used in skills with their [`EnhanceValue.Stat`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements)'s as negative integers. |
| 1024 | Stun | Break effect. Stops unit from counter attacking. When unit has this Flag in their `BadIgnore`, unit can still be selected by foe's Fracture staff but is still immune from Break.<br><br>While you're able to edit the game so that player units are broken on player phase, as of writing, it's discouraged, for many reasons.<br><br> The UI will act as if the break status has been removed when it has not.<br><br>If the user used Call Doubles & initates attack, the doubles will deal damage, but it will only show in the battle forecast before you fight the enemy.<br><br>You won't be able to use Bonded Shield, Contract or Dance.<br><br>You're able to attack but you won't deal damage & will experience many animation issues. Such as T posing, camera zooms or if using Engage Attacks, screen may fade to black. The beginning of All for One's animation will play without the attacker having a weapon, then fade to black. These issues require you to skip the animation to proceed. Only Micaiah's, Byleth's, Tiki's Engage Attack animation will run properly. With Combat Animations on, the Engage Link between Emblem Edelgard & Byleth softlock the game. To remedy this, you can likely disable Engage Attacks from showing up in the Command Menu by having their skill `Condition`s check if unit isn't broken, skill is able to be selected.<br><br>This status can be cleared with Restore.<br><br>If there's stuff missing regarding this topic, click [here](https://discord.com/channels/1081322520516493384/1261795133230153728/1372741460776194230). |
| 2048 | Interact | Is used in a skill given to all Armored Units. Likely disables weapon triangle breaks but not skill breaks. Can't be used as a `BadState`? |
| 4096 | Decoy | Sets the skill target as a decoy, enemies will focus the afflicted unit during the next phase. Even in Maddening mode where enemies won't attack a unit they deal 0 damage to or have 0 hit against, they will attack! Used in Soren’s Assign Decoy. |
| 8192 | NotEnhance | Removes buffs to [`EnhanceValue.Stats`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements). |
| 65536 | Enhance | Might be purely visual? Enables a small blue arrow that is placed in the bottom right of the tile the unit's map model is on. Usually used in skills with their [`EnhanceValue.Stat`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#stat-enhancements)'s as positive integers. |
| 131072 | Immovable | Grants the unit immunity to skills that would otherwise move the skill holder. This includes the Smash effect. If unit is Immovable, unit can't `MoveSelf`, if Target is Immovable, unit can't `MoveTarget`. Unit cannot selected by foe's Entrap staves. Allies can't use Rescue, Warp or Rewarp unit, but unit can Rewarp themselves. Used in Anchor. |
| 262144 | NotMove | Like Freeze, but there's some differences. There's no icon, it can't be Restored, or be removed by Headlong Rush. |
| 524288 | NotWeaponWeight | Sets all weapon weight to 0. |
| 1048576 | NotChainAttacked | Foes can't chain attack. Is there a difference between this & giving foe a skill with `Timing="5" GiveTarget="2" RangeI="1" RangeO="99"` that gives their chain attacking allies `Timing="7" ActNames="攻撃回数;" ActOperations="=;" ActValues="0;"` with the EnableChaining [`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag)? |
| -2147483648 | IgnoreDebug |  |

### WeaponProhibit
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Prohibits the use of certain weapon types for the skill. Commonly used to limit weapons for Engage Attacks. Values can be combined.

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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Increases or decreases the value of stats. In the base game this increase is limited to 20 from all sources, but the value can be any integer between -40 to 40. A number like -21 can remove a +20 boost, -1 more of the same stat.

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

### Effect
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) [String] The effect that is displayed when the skill is active during a battle. Controls visual/sound effects for the skill, which can play on skill activation, shoot and hit, but also may serve a functional purpose. These are controlled in effect.xml, which you can modify to create your own ‘custom’ (to an extent) effects. Sometimes, the right effect can be the difference between your skill working & not working. Generic & Synchro effects differences unknown. While many Effects are unused in Skill.xml, they can all be used in it. They likely can't be used with all [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s.

Table of existing skill effects from effect.xml (Translations are from [DeepL](https://www.deepl.com/en/translator)):

| JP Sequence Name | English Translation | Effect Description |
|------------------|---------------------|--------------------|
| エフェクト無し | No effect | Sometimes even if your skill contains the Invisible flag, you'll still see an orange effect & hear the pop up sound. This disables that completely. Also having the `Effect` be just blank seems to do the same thing. |
| 汎用スキル | Generic Skill | Used in most skills. |
| 汎用ヒットスキル | Generic Hit Skill | Unused in Skill.xml & Chapter scripts. |
| シンクロスキル | Synchronization Skill | Used for Emblem sync skills. |
| エンゲージスキル | Engage Skill | Used in skills active when engaged with Emblems. |
| 毒ヒットスキル | Poison Hit Skill | Used in `SID_毒`, `SID_猛毒` & `SID_沈黙`. |
| 汎用ステータス上昇 | General Status Increase | Used in Instruct, Rally Spectrum & Assign Decoy. |
| 汎用ステータス下降 | Generic Status Descent | Unused in Skill.xml & Chapter scripts. |
| 汎用回復スキル | Generic Recovery Skill | Unused in Skill.xml & Chapter scripts. |
| 汎用スキル_発動ヒット | Generic Skill Active Hit | Used in Poison Strike & Savage Blow. |
| 汎用スキル_発動ステータス下降 | General Skill Lower Launch Status | Used in Seal Skills, Spirit Strike, Flickering Flower & other. Seemingly with any [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s from 2-15 & with combat animations on, the game transitions to the animation camera, but models won't appear. You cannot skip to proceed, so you're softlocked! |
| 汎用スキル_発動ステータス上昇 | General Skill Increase Launch Status | Unused in Skill.xml & Chapter scripts. |
| シンクロスキル_発動ヒット | Synchro Skill Active Hit | Unused in Skill.xml & Chapter scripts. |
| シンクロスキル_発動ステータス下降 | Synchro Skill Lower Launch Status | Used in Draconic Hex. Seemingly with any [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s from 2-15 & with combat animations on, the game transitions to the animation camera, but models won't appear. You cannot skip to proceed, so you're softlocked! |
| シンクロスキル_発動ステータス上昇 | Synchro Skill Activation Status Increase | Used in Shield Gambit. |
| エンゲージスキル_発動ヒット | Engage Skill Active Hit | Used in Attuned. |
| エンゲージスキル_発動ステータス下降 | Engage Skill Lower Launch Status | Used in Torrential Roar, for the stat nerf. |
| エンゲージスキル_発動ステータス上昇 | Engage Skill Increase Launch Status | Unused in Skill.xml & Chapter scripts. |
| 魔砲台無 | Useless Person | Unused in Skill.xml & Chapter scripts. |
| 魔砲台炎 | Magic Cannon Flame | Unused in Skill.xml & Chapter scripts.  |
| 魔砲台雷 | Magic Cannon Thunder | Unused in Skill.xml & Chapter scripts. |
| 魔砲台風 | Magic Cannon Typhoon | Unused in Skill.xml & Chapter scripts. |
| 魔砲台闇 | Magic Turret Dark | Unused in Skill.xml & Chapter scripts. |
| 魔砲台光 | Magic Turret Light | Unused in Skill.xml & Chapter scripts. |
| 火炎砲台 | Flame Battery | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m018.txt.bundle` There are skills with the same name, with two others chapter specific versions. One for Chapter 19 & one for Paralogue 13. Related to cannons? |
| 弓砲台 | Bow Battery | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m008.txt.bundle` There's a skill with the same name, with another version used specifically for Paralogue 10. Related to ballistae? |
| 全弾発射 | Firing All The Bullets | Unused in Skill.xml & Chapter scripts. However there are skills with similar names. Related to cannonballs? |
| 汎用エンゲージ技 | Generic Engage Technique | Used in Engage Attacks, but not all. |
| エンゲージ技_シグルド | Engage Technique Sigurd | Used in Override. |
| エンゲージ技_ロイ | Engage Technique Roy | Used in Blazing Lion. |
| エンゲージ技_ミカヤ | Engage Technique Micaiah | Used in Great Sacrifice. |
| エンゲージ技_アイク | Engage Technique Ike | Used in Great Aether.  |
| エンゲージ技_カムイ | Engage Technique Kamui (Corrin) | Used in Torrential Roar, for the command. |
| エンゲージ技_ベレト | Engage Technique Beret (Byleth) | Used in Goddess Dance. |
| エンゲージ技_G1 | Engage Technique_G1 | Used in Divine Blessing. |
| エンゲージ技_G4a | Engage Technique_G4a | Used in Cataclysm. |
| エンゲージ技_G4b | Engage Technique_G4b | Used in Cataclysm, Dragon class type version. |
| エンゲージ技_G6 | Engage Technique_G6 | Used in Giga Levin Sword. |
| エンゲージ技_G5 | Engage Technique_G5 | Used in Dark Inferno. |
| エンゲージ技_G0 | Engage Technique_G0 | Used in Houses Unite. |
| 火山弾 | Volcanic Projectiles | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g004.txt.bundle` & `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m023.txt.bundle` |
| 雪崩 | Avalanche | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m024.txt.bundle` |
| エンゲージビーム | Engage Beam | Unused in Skill.xml? but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m025.txt.bundle` |
| 大柱バリア | Main Pillar Barrier | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m025.txt.bundle` |
| ソンブルバリア_Lv4 | Sombron Barrier Lv4 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` likely related to Fell Barrier+++. |
| ソンブルバリア_Lv3 | Sombron Barrier Lv3 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` likely related to Fell Barrier++. |
| ソンブルバリア_Lv2 | Sombron Barrier Lv2 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` likely related to Fell Barrier+. |
| ソンブルバリア_Lv1 | Sombron Barrier Lv1 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` likely related to Fell Barrier. |
| ソンブルバリア_破壊 | Sombron Barrier Destroy | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` likely related to Fell Barrier when its destroyed. |
| ソンブル_消滅 | Sombron Extinguished | Unused in Skill.xml & Chapter scripts. |
| 魔法陣 | Magic Square or Magic Square Dots | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g001.txt.bundle` & `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\m026.txt.bundle` |
| 闇紋章士_召喚 | Dark Herald Summon | Unused in Skill.xml & Chapter scripts. |
| 闇紋章士_消滅 | Dark Herald Extinguished | Unused in Skill.xml & Chapter scripts. |
| 連動破壊 | Train disruptions caused by a concatenation of disintegrating trains | Unused in Skill.xml & Chapter scripts. |
| 水晶破壊 | Crystal Destruction | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g006.txt.bundle`? & `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\s006.txt.bundle` |
| カムイ竜脈 | Kamui Rejuvenation Vein | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\s007.txt.bundle` Name is like the `OverlapRange`s of Dragon Vein. |
| 橋起動 | Bridge Launch | Unused in Skill.xml but word is found in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\s009.txt.bundle` |
| 橋が落ちる | Bridge falls | Unused in Skill.xml & Chapter scripts. |
| ワープ演出 | Warp direction | Unused in Skill.xml & Chapter scripts. |
| ドロップアイテム | Drop Item | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g001.txt.bundle` |
| 魔法陣_G001 | Magic circle_G001 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g001.txt.bundle` |
| 火山弾_G004 | Volcanic Bullet_G004 | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g004.txt.bundle` |
| 水球 | Water Polo | Unused in Skill.xml & Chapter scripts. |
| 起動盤 | Starting Board | Unused in Skill.xml but used in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_scripts\g003.txt.bundle` |

## Skill Commands
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Skill Commands are the basis of skill modification. In simple terms, these are what can be put into `Conditions`, `ActNames` and more. This data primarily comes from `triabolical`, so thanks to them for compiling this data. For more detail, check out the [Engage Skill Commands Google Sheet](https://docs.google.com/spreadsheets/d/10csLzRQrtT3fhB7hSSR7oQRxzUdnLFi9LQOj_08lJlQ/edit?gid=0#gid=0).

| Class Name                       | Name(s)     |
|----------------------------------|-------------|
| PosXCommand                      | X           |
| PosZCommand                      | Z           |
| PosLowXCommand                   | x           |
| PosLowZCommand                   | z           |
| ForceCommand                     | 軍           |
| GenderCommand                    | 性別          |
| MapPhaseCommand                  | フェイズ        |
| UnitIdentCommand                 | 識別子         |
| LevelCommand                     | レベル         |
| InternalLevelCommand             | 内部レベル       |
| JobInternalLevelCommand          | 兵種の内部レベル    |
| TotalLevelCommand                | 総レベル        |
| GodLevelCommand                  | 神将レベル       |
| GodGoodWeaponCommand             | 紋章士の得意武器    |
| GodEngagingCommand               | エンゲージ中      |
| ExpCommand                       | 経験値         |
| HPCommand                        | HP          |
| MaxHPCommand                     | MaxHP       |
| StrCommand                       | 力           |
| TechCommand                      | 技           |
| QuickCommand                     | 速さ          |
| LuukCommand                      | 幸運          |
| DefCommand                       | 守備          |
| MagicCommand                     | 魔力          |
| MdefCommand                      | 魔防          |
| PhysCommand                      | 体格          |
| LinkStrCommand                   | 連動の力        |
| LinkTechCommand                  | 連動の技        |
| LinkQuickCommand                 | 連動の速さ       |
| LinkLuukCommand                  | 連動の幸運       |
| LinkDefCommand                   | 連動の守備       |
| LinkMagicCommand                 | 連動の魔力       |
| LinkMdefCommand                  | 連動の魔防       |
| LinkPhysCommand                  | 連動の体格       |
| JobRankCommand                   | 兵種ランク       |
| WeaponWeightCommand              | 武器の重さ       |
| WeaponKindCommand                | 武器の種類       |
| WeaponExpendCommand              | 武器の消費       |
| WeaponEnduranceCommand           | 武器の耐久値      |
| WeaponAttackCommand              | 武器攻撃力       |
| WeaponEfficacyCommand            | 武器特効        |
| RodTypeCommand                   | 杖の種類        |
| RodExpCommand                    | 杖経験値        |
| TerrainDefenseCommand            | 地形防御        |
| WeaponHitCommand                 | 武器命中        |
| WeaponAvoidCommand               | 武器回避        |
| WeaponInteractCommand            | 武器相性        |
| WeaponLevelCommand               | 武器レベル       |
| AttackAttributeCommand           | 攻撃属性        |
| WeaponAttributeCommand           | 武器属性        |
| UnitAttributeCommand             | ユニット属性      |
| SupportHitCommand                | 支援命中        |
| SupportAvoidCommand              | 支援回避        |
| TerrainAvoidCommand              | 地形回避        |
| WeaponCriticalCommand            | 武器必殺        |
| WeaponSecureCommand              | 武器必殺回避      |
| SupportCriticalCommand           | 支援必殺        |
| SupportSecureCommand             | 支援必殺回避      |
| SupportLevelCommand              | 支援レベル       |
| MoveDistanceCommand              | 移動距離        |
| MoveTypeCommand                  | 移動タイプ       |
| RangeUnitCountCommand            | 周囲のユニット数    |
| RangeFriendCountCommand          | 周囲の味方数      |
| RangeEnemyCountCommand           | 周囲の敵数       |
| FixedFriendCountCommand          | 行動済みの味方数    |
| FixedEnemyCountCommand           | 行動済みの敵数     |
| RangeGenderCountCommand          | 周囲の性別数      |
| AroundGenderCountCommand         | 周囲の隣接男女数    |
| UnitAroundCountdCommand          | 隣接ユニット数     |
| RelianceAroundTotalCommand       | 隣接支援合計値     |
| BattleSideCommand                | 立場          |
| BattleCountCommand               | 総戦闘回数       |
| BattleDistanceCommand            | 戦闘距離        |
| BattlePinchingCommand            | 挟撃中         |
| BattleEscortCommand              | 護衛中         |
| BattleArenaCommand               | 闘技場中        |
| OverlapCanRemoveCommand          | 配置除去可能      |
| BattleSceneResultMissCommand     | ミス          |
| BattleSceneResultHitCommand      | ヒット         |
| BattleSceneResultCriticalCommand | 必殺          |
| BattleSceneResultBreakCommand    | ブレイク        |
| BattleSceneResultEfficacyCommand | 特効          |
| BattleSceneResultCommand         | 攻撃結果        |
| BattleChainAttackCountCommand    | チェインアタック回数  |
| BattleChainGuardCountCommand     | チェインガード回数   |
| BattleChainAttackDefeatCommand   | チェインアタック撃破数 |
| UnitAttackCommand                | ユニット攻撃力     |
| UnitDefenseCommand               | ユニット防御力     |
| AttackCommand                    | 攻撃力         |
| DefenseCommand                   | 防御力         |
| HitCommand                       | 命中値         |
| CriticalCommand                  | 必殺値         |
| AvoidCommand                     | 回避値         |
| SecureCommand                    | 必殺回避        |
| ContinuousCommand                | 攻撃速度        |
| SkillCorrectCommand              | スキル確率補正     |
| GodSkillCorrectCommand           | 神将スキル確率補正   |
| ProbabilitySkillCommand          | スキル確率       |
| ProbabilityGodSkillCommand       | 神将スキル確率     |
| SimplePowerCommand               | 威力          |
| SimpleHitCommand                 | 命中率         |
| SimpleCriticalCommand            | 必殺率         |
| DamageCommand                    | ダメージ        |
| HealCommand                      | 回復          |
| BattleTimesCommand               | 手番回数        |
| TotalOrderCommand                | 総手番回数       |
| TotalActionCommand               | 総行動回数       |
| TotalAttackCommand               | 総攻撃回数       |
| TotalDamageCommand               | 総ダメージ       |
| TotalResultCommand               | 総攻撃結果       |
| TemporaryCommand                 | 一時変数        |
| GainExpCommand                   | 取得経験        |
| GainGoldCommand                  | 取得ゴールド      |
| DropItemRatioCommand             | アイテム落下率     |
| PickupItemCommand                | 拾得アイテム      |
| ActionCountCommand               | 行動回数        |
| AttackCountCommand               | 攻撃回数        |
| BlowRatioCommand                 | 吹き飛ばし率      |
| BlowDistanceCommand              | 吹き飛ばし距離     |
| UnitPersonCommand                | 個人判定        |
| UnitJobCommand                   | 兵種判定        |
| UnitGodCommand                   | 紋章士判定       |
| UnitSkillCommand                 | スキル所持       |
| ExpBattleGiveCountCommand        | 与戦闘経験累積数    |
| ExpDestroyCountCommand           | 撃破経験累積数     |
| ExpRodCountCommand               | 杖経験取累積数     |
| ExpInterferenceCountCommand      | 妨害杖経験累積数    |
| ExpDanceCountCommand             | 踊り経験累積数     |
| ReciveAttackCountCommand         | 被攻撃累積数      |
| BattleLastTargetCommand          | 最終戦闘相手      |
| EngageCountCommand               | エンゲージカウント   |
| EngageCountLimitCommand          | エンゲージカウント限界 |
| BattleDeadCommand                | 死亡          |
| BattleAliveCommand               | 生存          |
| BattleReviveCommand              | 復活          |
| ItemKindSwordCommand             | 剣           |
| ItemKindLanceCommand             | 槍           |
| ItemKindAxeCommand               | 斧           |
| ItemKindBowCommand               | 弓           |
| ItemKindDaggerCommand            | 短剣          |
| ItemKindMagicCommand             | 魔道書         |
| ItemKindRodCommand               | 杖           |
| ItemKindFistCommand              | 拳           |
| ItemKindSpecialCommand           | 特殊          |
| RodTypeBasicCommand              | 基本杖         |
| RodTypeHealCommand               | 回復杖         |
| RodTypeInterferenceCommand       | 妨害杖         |
| DifficultyNormalCommand          | ノーマル        |
| DifficultyHardCommand            | ハード         |
| DifficultyLunaticCommand         | ルナティック      |
| GameModeCasualCommand            | カジュアル       |
| GameModeClassicCommand           | クラシック       |
| Force1stCommand                  | １軍          |
| Force2ndCommand                  | ２軍          |
| Force3rdCommand                  | ３軍          |
| GoodCommand                      | 有利          |
| BadCommand                       | 不利          |
| JobRankLowCommand                | 下級職         |
| JobRankHighCommand               | 上級職         |
| GenderMaleCommand                | 男性          |
| GenderFemaleCommand              | 女性          |
| WeaponLevelSCommand              | Ｓ           |
| WeaponLevelACommand              | Ａ           |
| WeaponLevelBCommand              | Ｂ           |
| WeaponLevelCCommand              | Ｃ           |
| WeaponLevelDCommand              | Ｄ           |
| PhaseCurrentCommand              | 自軍          |
| PhaseOtherCommand                | 他軍          |
| BattleSideOffenseCommand         | 攻め          |
| BattleSideDefenseCommand         | 受け          |
| BattleSideChainOffenseCommand    | 援護          |
| BattleSideChainDefenseCommand    | 救援          |
| PersonIndexCommand               | 個人          |
| JobIndexCommand                  | 兵種          |
| ItemIndexCommand                 | アイテム        |
| PhysicalAttributeCommand         | 物理属性        |
| MagicAttributeCommand            | 魔法属性        |
| WalkAttributeCommand             | 歩行属性        |
| HorseAttributeCommand            | 騎馬属性        |
| HeavyAttributeCommand            | 重装属性        |
| FlyAttributeCommand              | 飛行属性        |
| DragonAttributeCommand           | 竜族属性        |
| EvilAttributeCommand             | 邪竜属性        |
| MorphAttributeCommand            | 異形属性        |
| NoneAttributeCommand             | 無属性         |
| FireAttributeCommand             | 炎属性         |
| ThunderAttributeCommand          | 雷属性         |
| WindAttributeCommand             | 風属性         |
| IceAttributeCommand              | 氷属性         |
| LightAttributeCommand            | 光属性         |
| DarkAttributeCommand             | 闇属性         |
| SkillIndexCommand                | スキル         |
| MoveCostCommand                  | 移動コスト       |

### UnitStatus
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) 
A list made for use with [Bad's Skill Commands Plugin](https://gamebanana.com/mods/574346), this is a list of potentially usable states that can be checked for.

Ignore if not using the above plugin, or if you are not [code modding](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading).
```csharp 
public enum Unit.Status {}
```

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

## To Do List/Need Testing
Will fill this list out eventually, but things that require testing or research are currently marked as such. 

Identifying terminology:

|||
|-|-|
| **Needs research**| The specific changes, or full extent of changes, made by a certain value are unknown. |
| **Needs testing** | The specific changes made by a certain value are generally understood, but require further testing to be confirmed. |

## Miscellaneous
Various resources for aspects of the skills file. In most cases meant to only be refreshers, not to teach you to understand their full use.

### XML Symbols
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

### Basic Terminology
The following are <strong>brief</strong> descriptions of basic terminology/concepts that you should understand to take full advantage of the skills document.

<strong>Boolean</strong> - A data type in programming that can only be true or false. 

<strong>Int</strong> - Short for integer. A data type that represents a whole number. Positive or negative. Not to be confused with the int() function, which returns a whole integer from its inputs.

<strong>Operand</strong> - Any value/variable that is manipulated by an operator. 

### Operators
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

### Common Math Functions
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
### Common Skill Data Types
The following are the (thus far undefined) data types that you’ll run into in the skills file. These are the data-types defined found in the header table at the top of the file.

PublicFile -<br>
PublicString - I may not bother defining these there’s not much point.

<strong>String</strong> - A data type that represents a sequence of characters, typically enclosed with “”. Often used for names and other values that need to be represented with text. 

<strong>String []</strong> - An array data type that can hold multiple strings.

<strong>Float</strong> - A data type that represents a floating-point number (i.e. a number with a decimal point). Can be positive or negative. 

<strong>Flag</strong> - Used to represent a boolean value, or combination of boolean values, as a single integer. As an easy example if you wanted to set a flag describing a food using the following values: 

1 - Hot<br>
2 - Cold<br>
4 - Spicy<br>
8 - Sour<br>
16 - Sweet<br>
32 - Bitter<br>
64 - Salty

You’d set the flag to be the combination of the values you want to be true. For example if a food was cold and sweet, the required values would be 2 + 16 which gives 18. If it were the inverse and you needed to set every other condition to be false, you would instead add 1 + 4 + 8 + 32 + 64 and set the flag as 109. 

<strong>u8/u16/u32</strong> - Data types that represent unsigned (positive only) integers. The number after the ‘u’ represents how many bits can be used to store the integer. Their maximum ranges are as follows:

u8 = 0 - 255<br>
u16 = 0 - 65,535<br> 
u32 = 0 - 4,294,967,295

<strong>s8/s16/s32</strong> - Similar to unsigned integers, but instead signed to show.. Sign. The ranges are as follows:

s8 = -128 - 127<br>
s16 = -32768 - 32767<br>
s32 = -2,147,483,648 - 2,147,483,648

### Skill Command Translations
Provided by Araragi [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

## Credits
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skillxml) Portions of this page was written with information from community documentation [found here.](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd)

Originally authored by Draz, the original credits have been appended here. Some contributors from this document may not be properly credited and are encouraged to add their names and contributions to these credits if desired.

### Community Documentation Credits
* Author: `Draz`

Thanks to the following contributors:

| Contributors | Contributions |
|--------------|---------------|
| `ZS`  `ltranc` `Bad`  | Additions |
| `RutileMarmot/Hydra` `picky—BA` `Erin Rose` | Additions, Testing |
| `Astro` | Sprite Dumping |
| `Heritor` | Useful Knowledge |
| `triabolical` `Deklou` | Findings |
| `Trais Nerv` `50% Cat 50% Girl`  `Hale's Own Troll` `Noob`  | Additions & maybe Testing? Unknown |

Everyone else who fixed mistakes in the [Google Doc](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd) & to all who helped who remain anonymous.

With information from Araragi’s [Skill Enums](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/Enums.md) & [Skill Acts documentation.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)