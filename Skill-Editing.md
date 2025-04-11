# Skill.xml

A breakdown of Skill.xml and relevant enums for fields.

## Fields
`SID` - A unique ID to identify and assing skills.

`Name` - A Message ID to give the skill a name that will be displayed on UI.

`Help` - A Message ID to give the skill help text displayed to describe the skill's effects.

`CommandName` - A Message ID to give the skill a name in the Command Window (alongside Wait, Engage, etc) during battle.

`CommandHelp` - A Message ID to give the skill a brief description in the Command Window.

`CommandWarning` - A Message ID to give a notification when a command is selected and cannot be activated. Used for Hector's Piercing Glare.

`RootCommandSid` - The root command of a skill. Used for Corrin/Camilla's Dragon Veins.

`IconKind` - The type of icon, the default value is `0`. Used for effectiveness at a value of `1`.

`IconLabel` - The icon the skill will use. Icons are automatically assigned by `SID` but this field can give a skill a different icon.

`IconBmap` - The icon used on the battle map.

`Priority` - Skills with higher priorities take precedent over skills with lower priority. Used for upgrading skills such as Vantage to Vantage+. Leave at `0` if skill does not have an upgrade.

`Layer` - Unknown and Unused.

`Order` - When the skill will do its effects. Higher order means it will take priority over other effects. For example, Unit A attacks Unit B. Unit A has a skill to increase damage by 3 and Unit B has a skill that halves damage. If A's skill has a higher order than B, then the damage gained by the skill will NOT be halved.

`Cycle` - When the skill is advanced in its `Life`.

`Life` - How long a skill last in accordance to its `Cycle`.

`Timing` - When the skill activates or is in effect.

`Target` - Who the skill will affect. `0` is self, `1` is enemy and `2` is ally. Relative to the skill owner.

`Frequency` - Unknown.

`Stand` - Makes a skill activate only if a certain side initiates. `1` is unit initiation and `2` is enemy initiation.

`Action` - Makes a skill activate only if a certain side is attacking. `1` is unit actions and `2` is enemy actions.

`Condition` - What needs to be fulfilled in order for the skill to take effect.

`ActNames` - What parameter about the skill/unit/enemy/etc will be modified by the skill. Each `ActName` is separated by a semicolon.

`ActOperation` - What operation will be done to `ActNames`. Separated by a semicolon.

`ActValues` - The value by which `ActNames` are modified by with respect to `ActOperation`.

`AroundCenter` - The center of which `AroundName`, `AroundOperation` and `AroundValue` will occur.

`AroundCondition` - Same as `Condition` but for an area around the `AroundCenter`.

`AroundName` - Same as `ActNames` but for an area around the `AroundCenter`.

`AroundOperation` - Same as `ActOperation` but for an area around the `AroundCenter`.

`AroundValue` - Same as `ActValues` but for an area around the `AroundCenter`

`GiveTarget` - The target of the `GiveConditions` and `GiveSids`.

`GiveConditions` - Conditions that must be fulfilled for `GiveTarget` to receive `GiveSids`.

`GiveSids` - The SIDs that will be given to `GiveTarget`.

`RemoveSids` - The SIDs that will be removed from `GiveTarget`.

`SyncConditions` - Conditions required to be met for `SyncSids` to be received by a unit.

`SyncSids` - The SIDs that will be synced to a unit. Usually done in favor of `GiveSids` for Engage Attack bonuses.

`RebirthSid` - Unknown.

`EngageSid` - Allows skills to be upgraded when engaging with an Emblem. Unknown how it fully works but is used to upgrade Eirika/Ephraim's Brace skills into Eclipse Brace.

`ChangeSid` - Allows skills to switch between other ones. Primarily used for Eirika and her skills.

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

`ZocType` - The enum that determines what happens in `ZocRange`. `1` is minimum move cost, `2` is maximum move cost and `3` prevents movement.

`Work` - This value determines what will be done by `WorkOperation` and `WorkValue`.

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

`Flag` - A value used to determine various effects, uses and properties of skills.

`Efficacy` - Grants effectiveness to a certain enemy type. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

`EfficacyValue` - The damage multiplier caused by this skill to `Efficacy` type. Commonly `3` for most effectiveness skills.

`EfficacyIgnore` - Ignores effectiveness damage from this value.

`BadState` - This value sets status conditions if the skill is present on a unit.

`BadIgnore` - Grants immunity to this value of `BadState`.

`WeaponProhibit` - Prohibits the use of certain weapon types for the skill. Commonly used to limit weapons for Engage Attacks.

`EnhanceLevel` - Increases the effective level of the unit. Used in Roy's Rise Up skill. 

`EnhanceValue.Stat` - Increases the value of `Stat`. In the base game this increase is limited to 20 from all sources. 

`WeaponLevel.Weapon` - Increases the weapon level of `Weapon`. Used in Micaiah's Cleric skill.

`EquipIids` - Forces the equipment of a certain `IID`. Used commonly in some Engage Attacks such as Warp Ragnarok and Summon Heroes. 

`Effect` - The effect that is displayed when the skill is active during a battle. 

`InheritanceCost` - The SP required to inherit the skill from an Emblem. 

`InheritanceSort` - The position of a skill in the inheritance list. Lower values are higher on the list.

## Enums
Various enums for fields. Not all enums are presented here as they are relevant to other xml datas in addition to Skill. See [Common Flags/Enums](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) for these values.

### Timing
```csharp 
	public enum Timings
	{
		None = 0,
		Always = 1,
		BattleBefore = 2,
		BattleDetail = 3,
		BattleInvoke = 4,
		BattleStart = 5,
		OrderStart = 6,
		ActionStart = 7,
		AttackStart = 8,
		AttackBranch = 9,
		HitBefore = 10,
		HitAfter = 11,
		HitAffect = 12,
		AttackEnd = 13,
		ActionEnd = 14,
		OrderEnd = 15,
		BattleEnd = 16,
		BattleResult = 17,
		BattleAfter = 18,
		Around = 19,
		Support = 20,
		BattleCommand = 21,
		ActionCommand = 22,
		OverlapCommand = 23,
		SupportCommand = 24,
		FixedNone = 25,
		FixedDone = 26,
		PhaseStart = 27
	}
```
### Stand
```csharp
	public enum Stands
	{
		None = 0,
		Offence = 1,
		Defence = 2
	}
```
### Action
```csharp
	public enum Actions
	{
		None = 0,
		Offence = 1,
		Defence = 2
	}
```
### Target
```csharp
	public enum Targets
	{
		Target = 0,
		Enemy = 1,
		Friend = 2,
		Destroy = 3,
		Pierce = 4,
		Range = 5,
		Around = 6,
		Overlap = 7
	}
```
### Cycle
```csharp
	public enum Cycles
	{
		None = 0,
		Map = 1,
		PhaseBefore = 2,
		PhaseAfter = 3,
		Fixed = 4,
		Engaged = 5,
		Battled = 6,
		BattledOf = 7,
		BattledDf = 8
	}
```
### Operation
These values should not be used in Act/Around. Symbols such as + or - are used.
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
### Work
```csharp
	public enum Works
	{
		None = 0,
		ItemHealScale = 1,      // Item Healing Factor
		JobGrowChange = 2,      // Class Growths
		TotalGrowChange = 3     // Class + Personal Growths
	}
```
### ZOC
```csharp
	public enum Zocs
	{
		None = 0,
		CostMin = 1,
		CostMax = 2,
		NotMove = 3
	}
```

### BadState/BadIgnore
```csharp
	public enum States
	{
		None = 0,
		Poison = 1,
		DeadlyPoison = 2,
		SeverePoison = 4,
		Heal = 8,
		Sleep = 16,
		Silence = 32,
		Charm = 64,
		Confusion = 128,
		Freeze = 256,
		Weakness = 512,
		Stun = 1024,
		Interact = 2048,
		Decoy = 4096,
		NotEnhance = 8192,
		Enhance = 65536,
		Immovable = 131072,
		NotMove = 262144,
		NotWeaponWeight = 524288,
		NotChainAttacked = 1048576,
		IgnoreDebug = -2147483648,
		PoisonMask = 7
	}
```
### Flag
> Typos in flag names such as `OnlyRecvoerRod` are intentional and are representative of what is obtained from the game itself.
```csharp
	public enum Flags : long
	{
		Invisible = 1,
		EngageAttack = 2,
		EngageCharge = 4,
		EngageLink = 8,
		EngageWait = 16,
		EngageSummon = 32,
		IgnoreEngageAttacking = 64,
		IgnoreNoEngageAttacking = 128,
		EnableChaining = 256,
		EnableDestory = 512,
		EnableCannon = 1024,
		EnableRod = 2048,
		IgnoreAlone = 4096,
		IgnoreMultiAttacking = 8192,
		IgnoreTraining = 16384,
		IgnoreTraial = 32768,
		IgnoreSimulation = 65536,
		ExclusiveDance = 131072,
		RevengeAutoEquip = 262144,
		SwapOrder = 524288,
		InterruptOrder = 1048576,
		ContinueBattle = 2097152,
		ForceLateOrder = 4194304,
		EachSupport = 8388608,
		Reactable = 16777216,
		Remagicable = 33554432,
		BeforeMove = 67108864,
		AllowChainAttack = 134217728,
		AllowChainGuard = 268435456,
		AllowEngageGuard = 536870912,
		ForceChainAttack = 1073741824,
		JoinChainAttack = 2147483648,
		RangeReliance = 4294967296,
		PickupReliance = 8589934592,
		MoveCostFree = 17179869184,
		MoveEnemyPass = 34359738368,
		ResetDisorder = 68719476736,
		ItemHealAround = 137438953472,
		ItemHealGive = 274877906944,
		SelfHealRod = 549755813888,
		OnlyRecvoerRod = 1099511627776,
		DecayEnhance = 2199023255552,
		SubEngageCountLimit = 4398046511104,
		ReverseCount = 8796093022208,
		ReCooking = 17592186044416,
		BasisSkill = 35184372088832,
		Unstoppable = 70368744177664,
		HideChangeGod = 140737488355328,
		OverExpChange = 281474976710656,
		MoveFly = 562949953421312,
		ViewRestriction = 1125899906842624,
		HasIconBmap = 9007199254740992,
		HasContract = 18014398509481984,
		HauntChainAttack = 36028797018963968,
		HasRootCommand = 72057594037927936,
		HasZOC = 144115188075855872,
		HasWork = 288230376151711744,
		HasVision = 576460752303423488,
		NotCondition = 1152921504606846976,
		HasCondition = 2305843009213693952,
		HasEnhance = 4611686018427387904,
		HasRangeTarget = -9223372036854775808,
		IgnoreMask = 127168
	}
```
### IconKind
```csharp
	public enum IconKinds
	{
		None = 0,
		Efficacy = 1,
		Category = 2
	}
```
### GiveTarget
```csharp
	public enum GiveTargets
	{
		Target = 0,
		Self = 1,
		Chain = 2,
		Around = 3,
		Dance = 4
	}
```
### AroundCenter
```csharp
	public enum AroundCenters
	{
		None = 0,
		Self = 1,
		Target = 2,
		Link = 3
	}
```
### AroundTarget
```csharp
	public enum AroundTargets
	{
		None = 0,
		Friend = 1,
		Enemy = 2,
		Both = 3
	}
```
### Frequency
```csharp
	public enum Frequencies
	{
		Every = 1,
		First = 2,
		Last = 4,
		Mask = 7
	}
```
### UnitStatus
```csharp
	public enum Unit.Status
	{
		Fixed = 1;
   		MoveNotAllow = 2;
    		MustSortie = 4;
    		NeverSortie = 8;
    		DontPosChange = 16;
    		DangerShowing = 32;
    		ChainGuard = 64;
    		DualGuard = 128;
    		Sortie = 256;
    		Dead = 512;
    		EscapeHere = 1024;
    		DiedHere = 2048;
    		JoinHere = 4096;
    		PureHide = 8192;
    		DisposHide = 16384;
    		ViewOut = 32768;
    		UnderRoof = 65536;
    		LockedUpdate = 131072;
    		Removing = 262144;
    		Remagicing = 524288;
    		Rerewarping = 1048576;
    		Guest = 2097152;
    		DisposGuset = 4194304;
    		Engaging = 8388608;
    		EngageAttack = 16777216;
    		EngageLinked = 33554432;
    		EngageAttacked = 67108864;
    		Vision = 134217728;
    		ExistDead = 268435456;
    		Continued = 536870912;
    		Defect = 1073741824;
    		BowCannon = 4294967296;
    		MagicCannon = 8589934592;
    		FireCannon = 17179869184;
    		IgnoreWholeSkill = 68719476736;
    		IgnoreEquipSkill = 137438953472;
    		IgnoreEquipEnhance = 274877906944;
    		RelayLeave = 549755813888;
    		IgnoreImmortal = 1099511627776;
    		IgnoreGodUnit = 2199023255552;
    		IgonreMapEnhance = 4398046511104;
    		BeforeSortied = 8796093022208;
    		IgnoreSupportedSkill = 17592186044416;
    		Summon = 35184372088832;
    		Lockon = 70368744177664;
    		Reacted = 140737488355328;
    		HoldHp = 281474976710656;
    		IgnoreMapHistory = 562949953421312;
   		ChangeEngaged = 1125899906842624;
    		LockedSupport = 2251799813685248;
    		HideImage = 8192;
    		HideRender = 122880;
    		NotTarget = 65536;
    		InitMapBegin = 1130298490224924;
    		InitPhaseBegin = 1125899906842816;
    		InitPhaseEnd = 1548112424075265;
    		InitMapEnd = 3874680177943037;
    		DeadMask = 268438016;
    		GuardMask = 192;
    		EngageMask = 125829248;
    		FixedMask = 70368744177857;
    		CannonMask = 30064771072;
    		ReactionMask = 1835008;
    		SaveMask = -1;
	}
```

## Skill Commands
Skill Commands are the basis of skill modification. In simple terms, these are what can be put into `Conditions`, `ActNames` and more. This data primarily comes from triabolical, so thanks to them for compiling this data. For use in Skill.xml, the `Name(s)` column is what should be used.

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

## Blank Skill Line
A blank skill line for simple copy and pasting with default values from RutileMarmot/Hydra.

```
<Param Out="" Sid="SID_MonkeSeeMonkeDo" Name="" Help="" CommandName="" CommandHelp="" CommandWarning="" RootCommandSid="" IconKind="0" IconLabel="" IconBmap="" Priority="0" Layer="0" Order="0" Cycle="0" Life="0" Timing="0" Target="0" Frequency="0" Stand="0" Action="0" Condition="" ActNames="" ActOperations="" ActValues="" AroundCenter="0" AroundTarget="0" AroundCondition="" AroundName="" AroundOperation="" AroundValue="" GiveTarget="0" GiveCondition="" GiveSids="" RemoveSids="" SyncConditions="" SyncSids="" RebirthSid="" EngageSid="" ChangeSids="" CooperationSkill="" HorseSkill="" CovertSkill="" HeavySkill="" FlySkill="" MagicSkill="" PranaSkill="" DragonSkill="" AttackRange="" OverlapRange="" OverlapTerrain="" ZocRange="" ZocType="0" Work="0" WorkOperation="" WorkValue="0" Power="0" Rewarp="0" Removable="0" VisionCount="0" Cost="0" MoveSelf="0" MoveTarget="0" RangeTarget="0" RangeI="0" RangeO="0" RangeAdd="0" RangeExtend="0" Flag="0" Efficacy="0" EfficacyValue="0" EfficacyIgnore="0" BadState="0" BadIgnore="0" WeaponProhibit="0" EnhanceLevel="0" EnhanceValue.Hp="0" EnhanceValue.Str="0" EnhanceValue.Tech="0" EnhanceValue.Quick="0" EnhanceValue.Luck="0" EnhanceValue.Def="0" EnhanceValue.Magic="0" EnhanceValue.Mdef="0" EnhanceValue.Phys="0" EnhanceValue.Move="0" WeaponLevel.None="0" WeaponLevel.Sword="0" WeaponLevel.Lance="0" WeaponLevel.Axe="0" WeaponLevel.Bow="0" WeaponLevel.Dagger="0" WeaponLevel.Magic="0" WeaponLevel.Rod="0" WeaponLevel.Fist="0" WeaponLevel.Special="0" EquipIids="" Effect="エフェクト無し" InheritanceCost="0" InheritanceSort="0" />
```

## Credits

Portions of this page was written with information from community documentation [found here.](https://docs.google.com/document/d/1Oix1sVU-tN-hMYy1O7wRCTykntiuuBcYJSxm-sZeerc/edit#heading=h.sb0nhpe8owkd)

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

With information from Araragi’s [Skill Enums documentation.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/Enums.md)
