# Skill.xml

This page is a work in progress. If there is something missing, you may find it in the Google Doc linked in the [Credits](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Credits) section, the Google Sheet linked in the [Skill Commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill-Commands) section or somewhere within the server messages of the [Fire Emblem Divorce Discord server](https://discord.com/channels/1081322520516493384/1081322771277156382/1197603925394722837) or the [old Discord server](https://discord.gg/5ANBhPS). Please look at all resources first before asking questions in the [Fire Emblem Discord server](https://discord.com/channels/1081322520516493384/1081322771277156382/1197603925394722837).

A breakdown of Skill.xml and relevant enums for fields. Much of the info here is tried & tested but you may run into things that haven't been reported or not 100% accurate. If you do, feel free to edit the page!

## Blank Skill Line
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) A blank skill line for simple copy and pasting with default values from RutileMarmot/Hydra.

```
<Param Out="" Sid="SID_MonkeSeeMonkeDo" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
```

## Fields

| Group | Fields | 
|-------|--------|
|  |  |
|  |  |
|  |  |


`SID` - A unique ID to identify and assign skills.

`Name` - A Message ID to give the skill a name that will be displayed on UI. If you want your `IconLabel` to pop up during activation, this is required!

`Help` - A Message ID to give the skill help text displayed to describe the skill's effects.

`CommandName` - A Message ID to give the skill a name in the Command Window (alongside Wait, Engage, etc) during battle. The Message ID for the `CommmandName` must end in `_CMD` in order to work?

`CommandHelp` - A Message ID to give the skill a brief description in the Command Window.

`CommandWarning` - A Message ID to give a notification when a command is selected and cannot be activated. Used for Hector's Piercing Glare.

`RootCommandSid` - The root command of a skill. Used for Corrin/Camilla's Dragon Veins.

[`IconKind`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconKind) & [`IconLabel`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#IconLabel)

`IconBmap` - The icon used on the battle map on the bottom right of the tile the map character model is on. The game just uses the pictures labeled as Effect Icons located [here](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/210389/) as `IconBmap`'s, but anything can be used as an `IconBmap`. As long as you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites).

`Priority` - Skills with higher priorities take precedent over skills with lower priority. Used for upgrading skills such as Vantage to Vantage+. Leave at `0` if skill does not have an upgrade.

`Layer` - Unknown and Unused.

`Order` - When the skill will do its effects. Higher order means it will take priority over other effects. For example, Unit A attacks Unit B. Unit A has a skill to increase damage by 3 and Unit B has a skill that halves damage. If A's skill has a higher order than B, then the damage gained by the skill will NOT be halved.

[`Cycle`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle) & [`Life`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Life)

[`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)

[`Target`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Target)

[`Frequency`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Frequency)

[`Stand`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Stand)

[`Action`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action)

`Condition` - What needs to be fulfilled in order for the skill to take effect.

`ActNames` - What parameter about the skill/unit/enemy/etc will be modified by the skill. Each `ActName` is separated by a semicolon.

`ActOperation` - What operation will be done to `ActNames`. Separated by a semicolon.

`ActValues` - The value by which `ActNames` are modified by with respect to `ActOperation`.

[`AroundCenter`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundCenter)

[`AroundTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#AroundTarget)

`AroundCondition` - Same as `Condition` but for an area around the `AroundCenter`.

`AroundName` - Same as `ActNames` but for an area around the `AroundCenter`.

`AroundOperation` - Same as `ActOperation` but for an area around the `AroundCenter`.

`AroundValue` - Same as `ActValues` but for an area around the `AroundCenter`

[`GiveTarget`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#GiveTarget)

`GiveCondition` - Conditions that must be fulfilled for `GiveTarget` to receive `GiveSids`.

`GiveSids` - The SIDs that will be given to `GiveTarget`.

`RemoveSids` - The SIDs that will be removed from `GiveTarget`.

`SyncConditions` - Conditions required to be met for `SyncSids` to be received by a unit.

`SyncSids` - The SIDs that will be synced to a unit. Usually done in favor of `GiveSids` for Engage Attack bonuses.

`RebirthSid` - Unknown.

`EngageSid` - Allows skills to be upgraded when engaging with an Emblem. Unknown how it fully works but is used to upgrade Eirika/Ephraim's Brace skills into Eclipse Brace.

`ChangeSids` - Allows skills to switch between other ones. Primarily used for Eirika and her skills.

`CooperationSkill` - The skill will be replaced by the SID of this skill if unit is of the `Backup` type.

`HorseSkill` - The skill will be replaced by the SID of this skill if unit is of the `Calvary` type.

`CovertSkill` - The skill will be replaced by the SID of this skill if unit is of the `Covert` type.

`HeavySkill` -  The skill will be replaced by the SID of this skill if unit is of the `Armored` type

`FlySkill` -  The skill will be replaced by the SID of this skill if unit is of the `Flying` type

`MagicSkill` -  The skill will be replaced by the SID of this skill if unit is of the `Mystical` type

`PranaSkill` -  The skill will be replaced by the SID of this skill if unit is of the `Qi Adept` type

`DragonSkill` -  The skill will be replaced by the SID of this skill if unit is of the `Dragon` type

`AttackRange` - The attack range of Area of Effect skills. Defined in Range.xml.

`OverlapRange` - Range used for skills that overlap with terrain. The terrain set is defined in `OverlapTerrain`.

`OverlapTerrain` - Terrain that is set in the `OverlapRange`. Defined in Terrain.xml

`ZocRange` - The range of the skill's Zone of Control.

[`ZocType`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#ZocType)

[`Work`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Work)

`WorkOperation` - The mathmatical operation done on `Work`.

`WorkValue` - The value that the `WorkOperation` will be done to `Work`.

`Power` - Effects not fully understood, some skills have this set to a value. Such skills are usually Engage Attacks.

`Rewarp` - The number of spaces a unit can warp. Used for Warp Ragnarok.

`Removable` - The number of spaces a unit can move. Used for Canter.

`VisionCount` - The number of doubles spawned. Used for Call Doubles.

`Cost` - The amount of Engage turn spent to use this skill. Used for the Combat Arts of Edelgard, Dimitri and Claude.

`MoveSelf` - The number of spaces a unit will move when using this skill. Used in Advance and Swap.

`MoveTarget` - The number of spaces a target unit will move when using this skill. Used in Repostion.

`RangeTarget` - The weapon `Kind` that will be targeted by `RangeAdd` and `RangeExtend`. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

`RangeI` - The inner range of effect of the skill. `0` means it starts at the same tile as the target unit.

`RangeO` - The outer range of effect of the skill.

`RangeAdd` - Extends the range of `RangeTarget` by this many spaces.

`RangeExtend` - Extends the area of effect for `RangeTarget` by this many spaces.

[`Flag`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag)

`Efficacy` - Grants effectiveness to a certain enemy type. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

`EfficacyValue` - The damage multiplier caused by this skill to `Efficacy` type. Commonly `3` for most effectiveness skills.

`EfficacyIgnore` - Ignores effectiveness damage from this value.

[`BadState`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadState) & [`BadIgnore`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#BadIgnore)

`WeaponProhibit` - Prohibits the use of certain weapon types for the skill. Commonly used to limit weapons for Engage Attacks.

`EnhanceLevel` - Increases the effective level of the unit. Used in Roy's Rise Up skill. If `EnhanceLevel` is a positive integer and the `Cycle="1"`, `Timing` does not need to be 1. This is useful if you want to save some skill space.

`EnhanceValue.Stat` - Increases the value of `Stat`. In the base game this increase is limited to 20 from all sources. 

`WeaponLevel.Weapon` - Increases the weapon level of `Weapon`. Used in Micaiah's Cleric skill.`WeaponLevel.Weapon="1" = D`, `WeaponLevel.Weapon="5"` = S.

`EquipIids` - Forces the equipment of a certain `IID`. Used commonly in some Engage Attacks such as Warp Ragnarok and Summon Heroes. 

[`Effect`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Effect)

`InheritanceCost` - The SP required to inherit the skill from an Emblem. 

`InheritanceSort` - The position of a skill in the inheritance list. Lower values are higher on the list.

## Enums
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) Various enums for fields. Not all enums are presented here as they are relevant to other xml datas in addition to Skill. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

### IconKind
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) The type of icon, the default value is `0`. Used for effectiveness at a value of `1`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | [These](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211076/) [pictures](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/211077/). |
| 1 | Efficacy | [The pictures with outlines.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/sheet/209791/) |
| 2 | Category | Unknown & unused. |

### IconLabel
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) The icon the skill will use. Icons are automatically assigned by `SID` but this field can give a skill a different icon. Anything can be used as `IconLabel`, as long as its `IconKind="0"` and you follow the [rules](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites).

### Life
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) How long a skill last in accordance to its `Cycle`.

### Cycle
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) When the skill is advanced in its `Life`. Tied to `Life`, **needs research.** Determines when a skill expiration counter (starts at 0) should go +1. When this counter reaches the value determined in `Life`, the skill expires.

E.g., `Cycle=”7” Life=”4”` means that a skill will expire after the unit with the skill initiated four battles.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None |  |
| 1 | Map | Refers to the duration of a chapter. |
| 2 | PhaseBefore | Counter goes up at the beginning of player turn . |
| 3 | PhaseAfter | Counter goes up at the end of player turn. |
| 4 | Fixed | Refers to when a unit finishes its action. If you're using `Life="1"` but it doesn't work with your skill, try `Life="2"`. |
| 5 | Engaged | Used in Attuned. Counts engage durations. |
| 6 | Battled | Counter goes up after every battle of the unit (unclear, needs research). |
| 7 | BattledOf | Counter goes up after a battle the unit initiated. Staves cannot remove a `Life` of skills with this `Cycle`? |
| 8 | BattledDf | Counter goes up after a battle the foe initiated. |

### Timing
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) When the skill activates or is in effect.
| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Unknown/**Needs Testing** (Likely does nothing). |
| 1 | Always | Skill is always active. Used in stat boost skills, etc. |
| 2 | BattleBefore | Skill can activate before battle calculations are taken into effect, and specifically used for Attack Speed related skills, such as Air Raid, Chaos Style, and the enemy-only Darting Blow and Darting Stance. |
| 3 | BattleDetail | Skill can activate just before battle calculations are done for the pre-battle information screen. Used for many skills, including Fairy-Tale Folk, Fair Fight, Share Spoils, etc. |
| 4 | BattleInvoke | **Needs testing.** Used in Hold Out & World Tree. |
| 5 | BattleStart | Activates at the start of battle, typically for checks used during  damage calculations. Used in Merciless.  |
| 6 | OrderStart | **Needs testing.** |
| 7 | ActionStart | **Needs testing.** Frequently used in skills with the EnableChaining flag enabled. |
| 8 | AttackStart | **Needs testing.** On some skills that trigger before an attack, like Sandstorm and Grasping Void. |
| 9 | AttackBranch | **Needs testing.** Used in ‘Divine Pulse’ and ‘World Tree’. |
| 10 | HitBefore | Skill can activate just before a unit is about to be hit. Used in skills such as Smash+. |
| 11 | HitAfter | Skill can activate after unit is hit. Used in skills such as Hobble. Even though the Break status can be inflicted in other `Timing`'s, this specific `Timing` enables the Break text to show in the battle forecast & the Break animation? |
| 12 | HitAffect | Skill can activate as an additional effect during a hit. Used in skills such as Sol or Back At You. |
| 13 | AttackEnd | Skill can activate after an attack has finished. Used only in Break Defense. |
| 14 | ActionEnd | **Needs testing.** Unused on any skills in Version 2.0.0. |
| 15 | OrderEnd | **Needs testing.** May activate skill just before enemy action, or generally alter user action order. Used exclusively in Alacrity. |
| 16 | BattleEnd |**Needs testing.** Unused on any skills in Version 2.0.0. |
| 17 | BattleResult | Skill activates after battle finishes, effects after battle exp/item gain. Used in skills like ‘Void Curse’ and the ‘Get 500G’ type skills. |
| 18 | BattleAfter | Usually used for skills that have after battle effects like Draconic Hex, Dreadful Aura, and Savage Blow. |
| 19 | Around | Skill activates when condition occurs around the unit. Used in skills such as ‘Get Behind Me’ |
| 20 | Support | Skill is active constantly (assuming conditions are fulfilled), providing support to nearby allies. Used in skills such as ‘Mentorship’. |
| 21 | BattleCommand | Skill is activated when using a specific command menu selection that affects combat. Typically for combat art skills and gambits. Used in skills such as ‘Echo’, ‘Flame Gambit’ and ‘Run Through’. When this skill & `GiveTarget="1"` is used, the skills within its `GiveSids` are usually removed after the battle, unless those skills have a `Cycle` that is at least 3? |
| 22 | ActionCommand | Skill is activated when using a specific command menu selection that forces the unit to commit an action. Typically for movement/reposition skills. Used in skills such as Swap, Shove and Pivot. When skill has this `Timing` and its `Target="0"`, you're not able to give skills thorugh `GiveSids`? Also, when the `Target="0"`, the skill can be used against anyone & the battle forcecast will show the combat forecast against that unit, but they don't actually fight. You can't disable this through XML edits but you can make the skill so that the forecast doesn't show them fighting each other. |
| 23 | OverlapCommand | **Needs testing.** Skill is activated when using a specific command menu selection that affects nearby tiles. Used in Corrin/Camilla’s Dragon Veins. |
| 24 | SupportCommand | Skills with this `Timing` must have their `Target="2"` in order to work. Needs testing. Skill is activated when using a specific command menu selection that affects the unit or nearby allies. Used in Byleth’s ‘Instruct’ skills and ‘Shield Gambit’. |
| 25 | FixedNone | **Needs testing.** Skill is activated after the unit waits without attacking or using an item. Used in ‘Lifesphere’ and Alfred’s ‘Self-Improver’ |
| 26 | FixedDone | Skill activates after unit acts or waits, and conditions are filled. Used in ‘Quality Time’, ‘Groundswell’ and ‘Lost & Found’ |
| 27 | PhaseStart | Activates skill at the start of the unit's turn. Used in ‘Curious Dance’ and ‘Fell Spirit’ (A crash seems to occur when starting maps when setting スキル確率( 幸運 ) in Condition="". Potentially use `GiveCondition=""` as a workaround?) |

### Target
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) Who the skill will affect. Relative to the skill owner.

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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) Unknown.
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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) Skill may require a certain side to initiate action to activate.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who initiates action. |
| 1 | Offense | Skill activates if unit initiates action. |
| 2 | Defense | Skill activates if foe initiates action. |

### Action
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) Skill's activation may be dependent on who is acting.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Skill activates regardless of who is acting. |
| 1 | Offense | Skill activates during unit's action. |
| 2 | Defense | Skill activates during foe's action. |

### Operation
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) These values should not be used in Act/Around. Symbols such as + or - are used.
```csharp
	public enum Operations
	{
		None = 0,
		Equal = 1,
		Add = 2,
		Sub = 3,
		Mul = 4,
		Div = 5
	}
```

### AroundCenter
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) [s8] Defines the center of the skill’s area of effect (AOE), of where `AroundName`, `AroundOperation` and `AroundValue` will occur.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | There is no AOE center. (Set for non-aoe skills) |
| 1 | Self | AOE centered around the unit. |
| 2 | Target | AOE centered around the enemy. |
| 3 | Link | AOE centered around linked unit. See Attuned. |

### AroundTarget
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) [s8] Defines the target of skill’s area of effect (AOE)

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | There is no AOE center. (Set for non-aoe skills) |
| 1 | Self | AOE centered around the unit. |
| 2 | Target | AOE centered around the enemy. |
| 3 | Link | AOE centered around linked unit. See Attuned. |

### ZocType
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) The enum that determines what happens in `ZocRange`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | CostMin | Movement cost through the zone of control is reduced to 1. (See Clear the Way).  |
| 2 | CostMax | Unsure if this sets the zone of control to have movement costs be an absurdly high value of say 100, or something else. |
| 3 | NotMove | Prevents enemies moving to the spaces of the zone of control. See Piercing Gaze. |

### Work
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) This value determines what will be done by `WorkOperation` and `WorkValue`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Likely does nothing. |
| 1 | ItemHealScale | Modifies healing done by items **(or skills? Needs Testing).** Used exclusively in Celine’s ‘Gentle Flower’. |
| 2 | JobGrowChange | Modifies growth rates given by the unit's class. Used exclusively in Jean’s ‘Expertise’. |
| 3 | TotalGrowChange | Modifies either personal growth rates or combined personal+class growth rates (super likely to be the latter but requires research for confirmation). Used exclusively in Tiki’s ‘Starsphere’. |

### Flag
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) A value used to determine various effects, uses and properties of skills. Typos in flag names such as `OnlyRecvoerRod` are intentional and are representative of what is obtained from the game itself.
| Value | Term | Description |
|-------|------|-------------|
| 1 | Invisible | When this flag is set, the skill will not show its icon, name or display visually upon activation. Normally skills display at the moment of activation (i.e. a pop-up alongside an action), or a persistent visual indicator (such as the Normal mode specific Hit/Avo -X skills). Many skills with multiple components use this flag so popups do not appear after each sub-skill’s condition is satisfied. |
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
| 262144 | RevengeAutoEquip | This flag is set on Leif’s Adaptable. Probably allows the automatic weapon swap while defending. Determines the best weapon using the following criteria: 1. Allows the user to counterattack, 2. Has weapon triangle advantage, or at least does not have disadvantage, 3. Deals bonus damage, 4. Has the highest combined might, hit, crit, avoid, and dodge & 5. Has the highest position in the user's inventory. |
| 524288 | SwapOrder | This flag is set on Leif’s Vantage, Lyn’s Alacrity, and Hector’s Storm’s Eye+ (the Vantage effect specifically). Needs a bit more research to confirm, but it appears to reverse the intended order of upcoming attack progression (Vantage activates at battle start, while Alacrity activates at the end of the attacking unit’s first attack). |
| 1048576 | InterruptOrder | This flag is set on Marth’s Break Defenses. The exact function needs more research; in lieu of the skill itself adding an extra combat round, is it forcing an additional combat round of the attacking unit’s before combat progression continues as expected? |
| 2097152 | ContinueBattle | This flag is currently unused, and needs more research regardless. Forces the current combat to occur again, respecting the Condition field of the skill the flag is on. Unit and foe attack again using current stats, and prevents either from dying during the “first” combat, allowing them to attack during the Continued combat even after taking a fatal blow. Skills that reference a certain attack number will not trigger again in this combat, since the attack counts are also continued from the first combat. Only one skill can Continue a battle each combat, and the rest will simply not trigger, even if they would also do something else alongside Continuing the battle. ~Erin Rose, confirmation on all of this would be nice, as these are just my findings. |
| 4194304 | ForceLateOrder | This flag is set on the スマッシュ Smash property skill (that great weapons have) and Tiki Breath skills; these all have the 追撃不可 Cannot Followup property skill. As per description, this forces the unit with this skill to always attack last in combat if the user initiates combat. For some reason, having this flag enabled in the Smash property skill causes the game to always follow the rules of the スマッシュ skill if the Smash effect is used elsewhere. You can remove this restriction by instead removing the flag, and inserting a skill with this flag with `GiveSids`, using `GiveTarget="1"`. You may still run into restrictions depending on what you do with the Smash effect, but you'll likely be able to get what you want by editing other aspects of the skill? Credits to Deklou for [finding](https://gamebanana.com/mods/488454) this. |
| 8388608 | EachSupport | This flag is set on Vander’s Alabaster Duty, Clanne’s Verdant Faith, and Framme’s Crimson Cheer. It appears to function as follows: if the unit with the flag-active skill gives another unit another skill via GiveSids, the unit giving the skill will also receive it.If one unit gives another unit a skill through GiveSids, gives skill to both units (Vander/Clanne/Framme personals) |
| 16777216 | Reactable | This flag is set on Edelgard’s Raging Storm (the trigger effect) and Houses Unite+ (the move again effect). Think of it as a Galeforce enabling flag. |
| 33554432 | Remagicable | This flag is set on Celica’s Echo. Allows a second combat action but second action forces unit to use to use tomes. |
| 67108864 | BeforeMove | This flag is set on Roy’s Advance. This appears to allow movement prior to combat (as opposed to say the Swordmaster’s Run Through or Dimitri Bond Ring’s Paraselene). |
| 134217728 | AllowChainAttack | This flag is set on the チェインアタック許可 Can Chain Attack property skill. Pretty straightforward. |
| 268435456 | AllowChainGuard | This flag is set on the チェインガード許可 Can Chain Guard property skill. No prizes for guessing what this does. |
| 536870912 | AllowEngageGuard | This flag is set on Lucina’s Bonded Shield. As you’d expect, allows a unit to take a hit similar to Chain Guard, but with the Bonded Shield perk of taking no damage. Can activate an unlimited number of times per turn. Only active when the enemy initiates combat. If unit that has the Bonded Shield skill has the skill active but is broken, skill can't activate? Requires unit to be engaged (needs confirmation) |
| 1073741824 | ForceChainAttack | This flag is set on the 強制チェインアタック１マス / ２マス / ３マス Force Chain Attack Within 1 / 2 / 3 Spaces skills, that are associated with Chrom’s Giga Levin Sword+ (the Chain Attack effect), and Lucina’s All For One (with the 3 range being specific to Dragon type). This as expected forces all (allied) units within the defined radius to participate in a Chain Attack. |
| 2147483648 | JoinChainAttack | This flag is set on Lucina’s Dual Assist, the Divine Paralogue specific version of Robin’s Other Half, and what appears to be a pack attack skill for Phantom Wolves. This allows the unit with this flag-active skill to participate in a chain attack outside of their standard attack range (needs further testing when the Phantom Wolves arrive). Interestingly this doesn’t seem to be active on any skill or item relating to Lyn’s Doubles. |
| 4294967296 | RangeReliance | This flag is set on Corrin’s Quality Time. Unsure what the Range part implies at this stage, since Quality Time only affects directly adjacent allies, but otherwise this flag allows support (Reliance) points to be gained. |
| 8589934592 | PickupReliance | This flag is set on Byleth’s Lost and Found. There’s nothing else really to it. |
| 17179869184 | MoveCostFree | This flag is set on Sigurd’s Covert type Gallop. It ignores all standard terrain movement costs (though will need a bit more research to double check if it affects otherwise impassable terrain). |
| 34359738368 | MoveEnemyPass | This flag is set on the Thief’s Pass, and like its namesake allows a unit to pass through enemies. |
| 68719476736 | ResetDisorder | This flag is set on Tiki’s Lifesphere and Qi Adept type Divine Blessing, as a means to reset negative status effects. Bizarrely it’s not used in Micaiah’s Qi Adept type Great Sacrifice… |
| 137438953472 | ItemHealAround | This flag is set on Citrinne’s Generosity. Needs more research, but appears to give the effect of a healing item to surrounding units (as defined by the RangeI and RangeO parameters).Needs research. Activates skill when unit heals with item and allies are around? Used in Citrinne’s ‘Generosity’ |
| 274877906944 | ItemHealGive | This flag is set on Etie’s Energized. Needs more research, but appears to to trigger the skill’s effect (though Energized uses a `GiveSids` parameter specifically) after using a healing item. If this skill is the start of a "skill bloodline" and a skill with the Reactable flag enabled is in GiveSids, it won't work unless you're beside Alear. When you're beside Alear & it activates, it can constantly give you an extra action until your HP becomes full & items that heal HP can no longer be used. You can get it to work like expected, if a `Timing="20"` skill is the start of the skill bloodline & the `ItemHealGive` skill as it's child. |
| 549755813888 | SelfHealRod | This flag is set on the High Priest’s Self-Healing, and likely enables staff users to target themselves with healing staves. |
| 1099511627776 | OnlyRecvoerRod | This flag is set on Hortensia’s Big Personality. While intended to restrict the skill in question to  just healing staves, it affects a number of non-healing type staves (I will need to chase down the list again…) as well. |
| 2199023255552 | DecayEnhance | This flag is set on skill effects that have a decaying stat boost or penalty, such as the effect of Pure Water, Seal X skills, and Draconic Hex. |
| 4398046511104 | SubEngageCountLimit | This flag is set on the Divine Dragon’s Divine Spirit, and appears to have the same effect as the Deep Synergy bonus from Bond 20 with Emblems - that is, reducing the maximum engage meter count by 1. |
| 8796093022208 | ReverseCount | This flag is set on Timerra’s Racket of Solm. Its actual function is unknown and needs more research. |
| 17592186044416 | ReCooking | This flag is set on Bunet’s Seconds?. Needs more research, but appears to trigger specifically after eating a Meal. |
| 35184372088832 | BasisSkill | Skill’s modifiers to HP, Str, Mag, Dex, Spd, Def, Res, Lck, Bld, Mov, Hit, Crit, Avoid, Dodge do not apply a blue/red color on the stat and do not display as an effect granted by a Skill. (Used on the -10 Hit/Avoid and -20 Hit/Avoid Skills granted to enemies on Normal Mode) |
| 70368744177664 | Unstoppable |  |
| 140737488355328 | HideChangeGod | Used on Eirika and Ephraim’s Night and Day. |
| 281474976710656 | OverExpChange | Used on Veronica’s SP conversion. Possibly contains the entire function of the skill? |
| 562949953421312 | MoveFly | Used on Camilla’s Soar. Self Explanatory. |
| 1125899906842624 | ViewRestriction | Used on Ike’s Great Aether. (Don’t know what it does tho.) |
| 9007199254740992 | HasIconBmap |  |
| 18014398509481984 | HasContract |  |
| 36028797018963968 | HauntChainAttack |  |
| 72057594037927936 | HasRootCommand |  |
| 144115188075855872 | HasZOC |  |
| 288230376151711744 | HasWork |  |
| 576460752303423488 | HasVision |  |
| 1152921504606846976 | NotCondition |  |
| 2305843009213693952 | HasCondition |  |
| 4611686018427387904 | HasEnhance |  |
| -9223372036854775808 | HasRangeTarget |  |
| 127168 | IgnoreMask |  |

### BadState
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml)
This value sets status conditions if the skill is present on a unit. Some `BadState`s can be combined together.

### BadIgnore
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) Grants immunity to this value of `BadState`.

| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Needs testing. Unknown/No effect. |
| 1 | Poison | Poison effect. Adds an additional point of damage to DMG result if the inflicted unit takes additional DMG. |
| 2 | SeverePoison | Poison effect - two stacks. Adds two additional points of damage to DMG result if the inflicted unit takes additional DMG. |
| 4 | DeadlyPoison | Poison effect - three stacks. Adds three additional points of damage to DMG result if the inflicted unit takes additional DMG. |
| 7 | PoisonMask | **Needs testing.** Is the combination of all three poison flags? (1+2+4) |
| 8 | Heal | **Needs testing.** Used on Unyielding skills and Renewal. Triggers auto healing/start of turn recovery. |
| 16 | Sleep | **Needs testing.** When unit is inflicted, unit will have their action removed start of turn, but can be refreshed through Dances? |
| 32 | Silence | Silence effect. Stops unit from using tomes or staves for 1 turn. |
| 64 | Charm | **Needs testing.** Unused in version 2.0.0. When unit is inflicted, unit tries to move toward allies & fight them? When 2 or more allies are inflicted, they will move towards & try to battle each other? |
| 128 | Confusion | **Needs testing.** Causes enemy units to attack other enemy units.  |
| 256 | Freeze | Freeze effect. Stops unit from moving for 1 turn. |
| 512 | Weakness | **Needs testing.** Might be purely visual? Enables a small red arrow that is placed in the bottom right of the tile the unit's map model is on. Usually used in skills with their `EnhanceValue.Stat`'s as negative integers. |
| 1024 | Stun | Break effect. Stops unit from counter attacking during next combat, or until turn change. When unit has this Flag in their BadIgnore, unit can still be hit by Fracture by enemy staffers but is still immune from Breal. |
| 2048 | Interact | |
| 4096 | Decoy | Sets the skill target as a decoy, enemies will focus the afflicted unit during the next phase. Even in Maddening mode where enemies won't attack a unit they deal 0 damage or have 0 hit against, they will attack! Used in Soren’s Assign Decoy. |
| 8192 | NotEnhance | Disables skills with `BadState="512"` & `BadState="65536"` or removes buffs/nerfs to `EnhanceValue.Stats`? |
| 65536 | Enhance | Might be purely visual? Enables a small blue arrow that is placed in the bottom right of the tile the unit's map model is on. |
| 131072 | Immovable | Grants the unit immunity to skills that would otherwise move the skill holder. Unit cannot be moved by Entrap. Used in Anchor. |
| 262144 | NotMove |  |
| 524288 | NotWeaponWeight |  |
| 1048576 | NotChainAttacked |  |
| -2147483648 | IgnoreDebug |  |

### GiveTarget
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) The target of the `GiveConditions` and `GiveSids`.
| Value | Term | Description |
|-------|------|-------------|
| 0 | None | Usually "matches" whatever the `Target` of the skill is, if `Target="1"`, then the skill[s] within `GiveSids` are given to enemies. |
| 1 | Self | Skill is given to the current unit. |
| 2 | Chain | Skill is given to units participating in user’s combat via chain attack. Used exclusively in ‘All for One [Dragon]’. |
| 3 | Around | **Needs testing.** Gives skill to target (can be self), and those around target. Used in ‘Dreadful Aura’, ‘Attuned’ and ‘Racket of Solm’. |
| 4 | Dance | **Needs testing.** Gives skill to target if target is the recipient of a dance. Used exclusively in ‘Special Dance’. |

### Effect
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) [String] The effect that is displayed when the skill is active during a battle. Controls visual/sound effects for the skill, which can play on skill activation, shoot and hit. These are controlled in effect.xml, which you can modify to create your own ‘custom’ (to an extent) effects. Sometimes, the right effect can be the difference between your skill working & not working.

Table of existing skill effects from effect.xml (Translations are from [DeepL](https://www.deepl.com/en/translator)):
| JP Sequence Name | English Translation | Effect Description |
|------------------|---------------------|--------------------|
| エフェクト無し | No effect | Sometimes even if your skill contains the Invisible flag, you'll still see an orange effect & hear the pop up sound. This disables that completely. Also having the `Effect` be just blank seems to do the same thing?  |
| 汎用スキル | Generic Skill | |
| 汎用ヒットスキル | Generic Hit Skill |  |
| シンクロスキル | Synchronization Skill |  |
| エンゲージスキル | Engage Skill | |
| 毒ヒットスキル | Poison Hit Skill |  |
| 汎用ステータス上昇 | General Status Increase |  |
| 汎用ステータス下降 | Generic Status Downgrade | |
| 汎用回復スキル | Generic Recovery Skill | |
| 汎用スキル_発動ヒット | Generic Skill Initiated Hit | |
| 汎用スキル_発動ステータス下降 | General Skill Launch Status Down | |
| 汎用スキル_発動ステータス上昇 | Generic Skill Activation Status Increase | |
| シンクロスキル_発動ヒット | Synchro Skill Invoke Hit | |
| シンクロスキル_発動ステータス下降 | Synchro Skill Launch Status Down | |
| シンクロスキル_発動ステータス上昇 | Synchro Skill Activation Status Increase | This effect must be used if you want a unit to give themselves a skill using `Timing="24"`. |
| エンゲージスキル_発動ヒット | Engage Skill Launch Hit| |
| エンゲージスキル_発動ステータス下降 | Engage Skill Activation Status Down | |
| エンゲージスキル_発動ステータス上昇 | Engage Skill Termination Rise | |
| 魔砲台無 | Magic Cannon | |
| 魔砲台炎 | Magic Flame | |
| 魔砲台雷 | Magic Taiyon Lightning | |
| 魔砲台風 | Cannon Typhoon | |
| 魔砲台闇 | Magic_Battery_Dark | |
| 魔砲台光 | Flame Battery | |
| 火炎砲台 | Flame Battery (double check this) | |
| 弓砲台 | Bow Battery | |
| 全弾発射 | All bullets fired | |
| 汎用エンゲージ技 | Generic Engage Technique | |
| エンゲージ技_シグルド | Engage Sigurd | |
| エンゲージ技_ロイ | Engage Roy | |
| エンゲージ技_ミカヤ | Engage Micaiah | |
| エンゲージ技_アイク | Engage Ike | |
| エンゲージ技_カムイ | Engage Kamui (Corrin) | |
| エンゲージ技_ベレト | Engage Beret (Byleth) | |
| エンゲージ技_G1 | Engage_G1 | |
| エンゲージ技_G4a | Engage_G4a | |
| エンゲージ技_G4b | Engage_G4b | |
| エンゲージ技_G6 | Engage_G6 | |
| エンゲージ技_G5 | Engage_G5 | |
|エンゲージ技_G0 | Engage_G0 | |
| 火山弾 | Volcanic Bullet | |
| 雪崩 | Avalanche | |
| エンゲージビーム | Engaging Beam | |
| 大柱バリア | Pillar Barrier | |
| ソンブルバリア_Lv4 | Sombron Barrier Lv4 | |
| ソンブルバリア_Lv3 | Sombron Barrier Lv3 | |
| ソンブルバリア_Lv2 | Sombron Barrier Lv2 | |
| ソンブルバリア_Lv1 | Sombron Barrier Lv1 | |
| ソンブルバリア_破壊 | Sombron Barrier Destroy | |
| ソンブル_消滅 | Sombron Disappearance | |
| 魔法陣 | Sombron | |
| 闇紋章士_召喚 | Dark Herald Summon | |
| 闇紋章士_消滅 | Dark Mason_Disappearance | |
| 連動破壊 | Interlocking Destruction | |
| 水晶破壊 | Crystal Destruction | Used in the Byleth paralogue?  |
| カムイ竜脈 | Kamui Dragon Vein | |
| 橋起動 | Bridge Launch | |
| 橋が落ちる | Bridge falls | |
| ワープ演出 | Warp direction | |
| ドロップアイテム | Drop Item | |
| 魔法陣_G001 | Magic circle_G001 | |
| 火山弾_G004 | Volcanic_G004 | |
| 水球 | Water Ball | |
| 起動盤 | Launch Panel | |

## Skill Commands
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) This section is mostly for [code modding](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading). Skill Commands are the basis of skill modification. In simple terms, these are what can be put into `Conditions`, `ActNames` and more. This data primarily comes from triabolical, so thanks to them for compiling this data. For use in Skill.xml, the `Name(s)` column is what should be used. For more detail, check out the [Engage Skill Commands Google Sheet](https://docs.google.com/spreadsheets/d/10csLzRQrtT3fhB7hSSR7oQRxzUdnLFi9LQOj_08lJlQ/edit?gid=0#gid=0).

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
[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) 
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

## Credits

[Back to top of page.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Skill.xml) Portions of this page was written with information from community documentation [found here.](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd)

Originally authored by Draz, the original credits have been appended here. Some contributors from this document may not be properly credited and are encouraged to add their names and contributions to these credits if desired.

### Community Documentation Credits
* Author: `Draz`

Thanks to the following contributors:

* `ZS` - Additions
* `ltranc` - Additions
* `RutileMarmot/Hydra` - Additions, Testing
* `Bad` - Additions
* `picky—BA` - Additions, Testing
* `Astro` - Sprite Dumping
* `Heritor` - Useful Knowledge

Everyone else who contributed to the Google Doc. (You will be added later.)

With information from Araragi’s [Skill Enums documentation.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/Enums.md)