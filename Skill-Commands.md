> [!NOTE]
> This page is a work in progress. We highly encourage you to edit any Lythos & Cobalt wiki page that could use improvements!

Skill Commands are the basis of skill modification. In simple terms, most, but not all, of these can be put into `Condition`, `GiveCondition`, `SyncConditions` `ActNames` & `ActValues`. This data primarily comes from `triabolical`, so thanks to them for compiling this data. For more detail, check out the [Engage Skill Commands Google Sheet](https://docs.google.com/spreadsheets/d/10csLzRQrtT3fhB7hSSR7oQRxzUdnLFi9LQOj_08lJlQ/edit?gid=0#gid=0).

You can't always copy & paste command names & expect them to work, you should search them in Skill.xml to see how they're written. Not all of these Skill Commands are used but they may be used in other people's edited Skill.xmls so search those too.

There are more skill commands [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

When a skill command uses `(&quot;Portion_Of_String&quot;)` it will look for whatever ID has that portion of string, it doesn't matter if in it's in the middle of the string. An [example](https://youtu.be/CfZ6_O7IE9Q) of this ingame is Chrom allowing Alfred to chain attack twice when the skill was intended to just activate for Robin.

Many of the below commands can have `相手の` as a prefix. `相手の` basically means other, which could be Ally or Foe or both depending on rest of skill.

:white_check_mark: = Skill Command can be used, :x: = Skill Command can't be used.

For future editors, do not just move `Timings` into other sections, actually check if the skill command can be used in each field, as there are times where a skill commands can work in one field for one `Timing` but not in the other fields.

| Class Name | Name(s) | `相手の` accepted as prefix? | Notes | [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `Condition` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `GiveCondition` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `SyncConditions` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `ActNames` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `ActValues` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `ActValues(cond)` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) |
|-|-|-|-|-|-|-|-|-|-|-|
| MoveDistanceCommand | 移動距離 | | Used exclusively in Momentum[+]. Checks how many tiles unit has moved. | :white_check_mark: 3, 7<br>:x: | :white_check_mark: 24<br>:x: | | | | | |
| MoveCostCommand | 移動コスト | | Used exclusively in Air Raid. Checks for movement cost. | :white_check_mark: 2<br>:x: | | | | | | |
| MoveTypeCommand | 移動タイプ | | Used exclusively in Air Raid. Checks for unit move type, like flying, cavalry, infantry. | :white_check_mark: 2<br>:x: | | | | | | |
| PosXCommand | X | | X on its own represents all tiles in the X axis. | :white_check_mark: 2<br>:x: | | | | | | |
| PosZCommand | Z | | Z on its own represents all tiles in the Y axis. | :white_check_mark: 2<br>:x: | | | | | | |
| PosLowXCommand | x | | What's the difference between this & non low version? | :white_check_mark:<br>:x: | | | | | | |
| PosLowZCommand | z | | What's the difference between this & non low version? | :white_check_mark:<br>:x: | | | | | | |
| ForceCommand | 軍 | | Checks what team units are in. | :white_check_mark: 0, 3, 15<br>:x: | | | | | | |
| Force1stCommand | １軍 | | Player team. | :white_check_mark: 0, 3, 15<br>:x: | | | | | | |
| Force2ndCommand | ２軍 | | Enemy team. | :white_check_mark: 0<br>:x: | | | | | | |
| Force3rdCommand | ３軍 | | Ally team but also could mean additional yellow enemy team, as seen in Fell Xenologue 4. | :white_check_mark:<br>:x: | | | | | | |
| MapPhaseCommand | フェイズ | | | :white_check_mark:<br>:x: | | | | | | |
| PhaseCurrentCommand | 自軍 | | | :white_check_mark:<br>:x: | | | | | | |
| PhaseOtherCommand | 他軍 | | | :white_check_mark:<br>:x: | | | | | | |
| GenderCommand | 性別 | | | :white_check_mark: 3, 20<br>:x: | | | | | | |
| GenderMaleCommand | 男性 | | | :white_check_mark: 3, 20<br>:x: | | | | | | |
| GenderFemaleCommand | 女性 | | | :white_check_mark: 3, 20<br>:x: | | | | | | |
| UnitIdentCommand | 識別子 | | Used exclusively in Knightly Escort. | :white_check_mark: 20<br>:x: | | | | | | |
| LevelCommand | レベル | | | :white_check_mark: 3, 5 <br>:x: | | | | | | |
| InternalLevelCommand | 内部レベル | | | :white_check_mark:<br>:x: | | | | | | |
| JobInternalLevelCommand | 兵種の内部レベル | | | :white_check_mark:<br>:x: | | | | | | |
| TotalLevelCommand | 総レベル | | | :white_check_mark:<br>:x: | | | | | | |
| GodLevelCommand | 神将レベル | | | :white_check_mark: 20<br>:x: | | | | | | |
| GodGoodWeaponCommand | 紋章士の得意武器 | | | :white_check_mark: 8<br>:x: | | | | | | |
| GodEngagingCommand | エンゲージ中 | | | :white_check_mark: 0, 8, 12, 21, 27<br>:x: | | | | | | |
| EngageCountCommand | エンゲージカウント | | Affects & checks for charges for Engage Meter. | :white_check_mark: 18, 27<br>:x: | | | | | | |
| EngageCountLimitCommand | エンゲージカウント限界 | | Checks for maximum amount of charges Engage Meter can hold. | :white_check_mark: 18, 27<br>:x: | | | | | | |
| ExpCommand | 経験値 | | | :white_check_mark:<br>:x: | | | | | | |
| RodExpCommand | 杖経験値 | | | :white_check_mark:<br>:x: | | | | | | |
| GainExpCommand | 取得経験 | | | :white_check_mark: 17<br>:x: | | | | | | |
| ExpBattleGiveCountCommand | 与戦闘経験累積数 | | | :white_check_mark:<br>:x: | | | | | | |
| ExpDestroyCountCommand | 撃破経験累積数 | | | :white_check_mark:<br>:x: | | | | | | |
| ExpRodCountCommand | 杖経験取累積数 | | | :white_check_mark:<br>:x: | | | | | | |
| ExpInterferenceCountCommand | 妨害杖経験累積数 | | Affects all staves labeled as Offensive staves [here?](https://fireemblemwiki.org/wiki/Staff#Offensive_staves) | :white_check_mark:<br>:x: | | | | | | |
| ExpDanceCountCommand | 踊り経験累積数 | | | :white_check_mark:<br>:x: | | | | | | |
| GainGoldCommand | 取得ゴールド | | | :white_check_mark:<br>:x: | | | | | | |
| ItemIndexCommand | アイテム | | | :white_check_mark:<br>:x: | | | | | | |
| DropItemRatioCommand | アイテム落下率 | | | :white_check_mark:<br>:x: | | | | | | |
| PickupItemCommand | 拾得アイテム | | Lets unit obtain item in quotes. | :white_check_mark: 16-17<br>:x: | | | | | | |
| HPCommand | HP | | While HP can be changed to 0 in many [`Timing`s,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing), unit will not disappear until after combat or staff use. | :white_check_mark: 0-1, 3-5, 9, 12, 18, 24-27<br>:x: | | | | | | |
| MaxHPCommand | MaxHP | | | :white_check_mark: 0-1, 3-5, 12, 18, 24-27<br>:x: | | | | | | |
| StrCommand | 力 | | | :white_check_mark: 2-3, 7-8, 10, 18<br>:x: | | | | | | |
| TechCommand | 技 | | Dexterity. | :white_check_mark: 2-3, 6, 8-9, 12<br>:x: | | | | | | |
| QuickCommand | 速さ | | Speed. | :white_check_mark: 2-3, 5, 11<br>:x: | | | | | | |
| LuukCommand | 幸運 | | | :white_check_mark: 0, 2-3, 8-11, 17, 26<br>:x: | | | | | | |
| DefCommand | 守備 | | Doesn't consider TerrainDefense? | :white_check_mark: 2-3, 8<br>:x: | | | | | | |
| MagicCommand | 魔力 | | | :white_check_mark: 2-3, 7, 8, 10, 18<br>:x: | | | | | | |
| MdefCommand | 魔防 | | Resistance. Doesn't consider TerrainDefense? | :white_check_mark: 2-3<br>:x: | | | | | | |
| PhysCommand | 体格 | | Build. | :white_check_mark: 3-7, 22<br>:x: | | | | | | |
| LinkStrCommand | 連動の力 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkTechCommand | 連動の技 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkQuickCommand | 連動の速さ | | | :white_check_mark:<br>:x: | | | | | | |
| LinkLuukCommand | 連動の幸運 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkDefCommand | 連動の守備 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkMagicCommand | 連動の魔力 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkMdefCommand | 連動の魔防 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkPhysCommand | 連動の体格 | | | :white_check_mark:<br>:x: | | | | | | |
| JobRankCommand | 兵種ランク | | Checks if class is a base, special or advanced class. | :white_check_mark: 5<br>:x: | | | | | | |
| JobRankLowCommand | 下級職 | | Base Class if JobData.MaxLevel is 20, Special Class if JobData.MaxLevel is greater than 20. | :white_check_mark:<br>:x: | | | | | | |
| JobRankHighCommand | 上級職 | | Promoted or Advanced Class. | :white_check_mark: 5<br>:x: | | | | | | |
| OverlapCanRemoveCommand | 配置除去可能 | | Checks if terrain unit is in can be removed. | :white_check_mark: 26-27<br>:x: 0-25? | | | | | | |
| TerrainDefenseCommand | 地形防御 | | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) | :white_check_mark: 3<br>:x: 22 | | | | | | |
| TerrainAvoidCommand | 地形回避 | | | :white_check_mark: 3<br>:x: 22 | | | | | | |
| WeaponAvoidCommand | 武器回避 | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponHitCommand | 武器命中 | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponCriticalCommand | 武器必殺 | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponSecureCommand | 武器必殺回避 | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponWeightCommand | 武器の重さ | | | :white_check_mark: 3<br>:x: | | | | | | |
| WeaponExpendCommand | 武器の消費 | | Can't affect weapons with unlimited uses. | :white_check_mark: 3-4, 16-17<br>:x: | | | | | | |
| WeaponEnduranceCommand | 武器の耐久値 | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponAttackCommand | 武器攻撃力 | | | :white_check_mark: 3, 5, 8, 18<br>:x: | | | | | | |
| WeaponEfficacyCommand | 武器特効 | | | :white_check_mark: 8<br>:x: | | | | | | |
| WeaponInteractCommand | 武器相性 | | Checks if unit has weapon advantage. | :white_check_mark: 3-5, 11<br>:x: | | | | | | |
| GoodCommand | 有利 | | Weapon advantage. | :white_check_mark: 3, 5, 11<br>:x: | | | | | | |
| BadCommand | 不利 | | Weapon disadvantage. | :white_check_mark: 3, 5, 11<br>:x: | | | | | | |
| WeaponLevelCommand | 武器レベル | | | :white_check_mark: 3<br>:x: | | | | | | |
| WeaponLevelSCommand | Ｓ | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponLevelACommand | Ａ | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponLevelBCommand | Ｂ | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponLevelCCommand | Ｃ | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponLevelDCommand | Ｄ | | | :white_check_mark:<br>:x: | | | | | | |
| WeaponKindCommand | 武器の種類 | | | :white_check_mark: 0, 3-5, 8, 10-12<br>:x: | | | | | | |
| ItemKindSwordCommand | 剣 | | | :white_check_mark: 3, 8, 10-11<br>:x: | | | | | | |
| ItemKindLanceCommand | 槍 | | | :white_check_mark: 3<br>:x: | | | | | | |
| ItemKindAxeCommand | 斧 | | | :white_check_mark: 3<br>:x: | | | | | | |
| ItemKindBowCommand | 弓 | | | :white_check_mark: 3<br>:x: | | | | | | |
| ItemKindDaggerCommand | 短剣 | | | :white_check_mark: 3, 11<br>:x: | | | | | | |
| ItemKindMagicCommand | 魔道書 | | | :white_check_mark: 3-5, 10-11<br>:x: | | | | | | |
| ItemKindRodCommand | 杖 | | | :white_check_mark: 3-4, 12<br>:x: | | | | | | |
| ItemKindFistCommand | 拳 | | | :white_check_mark: 3<br>:x: | | | | | | |
| ItemKindSpecialCommand | 特殊 | | | :white_check_mark: 3<br>:x: | | | | | | |
| RodTypeCommand | 杖の種類 | | | :white_check_mark: 3<br>:x: | | | | | | |
| RodTypeBasicCommand | 基本杖 | | Represents all the other staffs that aren't offensive & don't heal HP? | :white_check_mark:<br>:x: | | | | | | |
| RodTypeHealCommand | 回復杖 | | | :white_check_mark:<br>:x: | | | | | | |
| RodTypeInterferenceCommand | 妨害杖 | | Staves labeled as Offensive staves [here?](https://fireemblemwiki.org/wiki/Staff#Offensive_staves) | :white_check_mark: 3<br>:x: | | | | | | |
| AttackAttributeCommand | 攻撃属性 | | | :white_check_mark: 3, 8, 12<br>:x: | | | | | | |
| PhysicalAttributeCommand | 物理属性 | | | :white_check_mark: 3, 8, 12<br>:x: | | | | | | |
| MagicAttributeCommand | 魔法属性 | | | :white_check_mark: 3, 8, 12<br>:x: | | | | | | |
| WeaponAttributeCommand | 武器属性 | | | :white_check_mark: 11<br>:x: | | | | | | |
| NoneAttributeCommand | 無属性 | | | :white_check_mark:<br>:x: | | | | | | |
| FireAttributeCommand | 炎属性 | | | :white_check_mark: 11<br>:x: | | | | | | |
| ThunderAttributeCommand | 雷属性 | | | :white_check_mark: 11<br>:x: | | | | | | |
| WindAttributeCommand | 風属性 | | | :white_check_mark: 11<br>:x: | | | | | | |
| IceAttributeCommand | 氷属性 | | | :white_check_mark:<br>:x: | | | | | | |
| LightAttributeCommand | 光属性 | | | :white_check_mark:<br>:x: | | | | | | |
| DarkAttributeCommand | 闇属性 | | | :white_check_mark:<br>:x: | | | | | | |
| UnitAttributeCommand | ユニット属性 | | | :white_check_mark:<br>:x: | | | | | | |
| WalkAttributeCommand | 歩行属性 | | | :white_check_mark:<br>:x: | | | | | | |
| HorseAttributeCommand | 騎馬属性 | | | :white_check_mark:<br>:x: | | | | | | |
| HeavyAttributeCommand | 重装属性 | | | :white_check_mark:<br>:x: | | | | | | |
| FlyAttributeCommand | 飛行属性 | | | :white_check_mark:<br>:x: | | | | | | |
| DragonAttributeCommand | 竜族属性 | | | :white_check_mark:<br>:x: | | | | | | |
| EvilAttributeCommand | 邪竜属性 | | | :white_check_mark:<br>:x: | | | | | | |
| MorphAttributeCommand | 異形属性 | | | :white_check_mark:<br>:x: | | | | | | |
| CheckClassTypeCommand | 戦闘スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| NoneClassTypeCommand | スタイル無し | | | :white_check_mark:<br>:x: | | | | | | |
| BackupClassTypeCommand | 連携スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| CavalryClassTypeCommand | 騎馬スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| CovertClassTypeCommand | 隠密スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| ArmoredClassTypeCommand | 重装スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| FlierClassTypeCommand | 飛行スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| MysticalClassTypeCommand | 魔法スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| QiAdeptClassTypeCommand | 気功スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| DragonClassTypeCommand | 竜族スタイル | | | :white_check_mark:<br>:x: | | | | | | |
| SupportHitCommand | 支援命中 | | | :white_check_mark:<br>:x: | | | | | | |
| SupportAvoidCommand | 支援回避 | | | :white_check_mark:<br>:x: | | | | | | |
| SupportCriticalCommand | 支援必殺 | | | :white_check_mark:<br>:x: | | | | | | |
| SupportSecureCommand | 支援必殺回避 | | | :white_check_mark:<br>:x: | | | | | | |
| SupportLevelCommand | 支援レベル | | | :white_check_mark:<br>:x: | | | | | | |
| RangeUnitCountCommand | 周囲のユニット数 | | | :white_check_mark: 0, 3, 24<br>:x: | | | | | | |
| RangeFriendCountCommand | 周囲の味方数 | | | :white_check_mark: 0, 3, 5, 12, 18, 20, 27<br>:x: | | | | | | |
| RangeEnemyCountCommand | 周囲の敵数 | | | :white_check_mark: 0, 3, 21, 24<br>:x: | | | | | | |
| FixedFriendCountCommand | 行動済みの味方数 | | Checks if allies have acted. | :white_check_mark: 3<br>:x: | | | | | | |
| FixedEnemyCountCommand | 行動済みの敵数 | | Checks if foes have acted. | :white_check_mark:<br>:x: | | | | | | |
| RangeGenderCountCommand | 周囲の性別数 | | | :white_check_mark: 20<br>:x: | | | | | | |
| AroundGenderCountCommand | 周囲の隣接男女数 | | | :white_check_mark: 3<br>:x: | | | | | | |
| UnitAroundCountdCommand | 隣接ユニット数 | | | :white_check_mark: 5<br>:x: | | | | | | |
| RelianceAroundTotalCommand | 隣接支援合計値 | | | :white_check_mark: 3<br>:x: | | | | | | |
| BattleSideCommand | 立場 | | Checks for others for specific battle parameters. | :white_check_mark: 7, 12, 19<br>:x: | | | | | | |
| BattleSideOffenseCommand | 攻め | | Opposite as below? | :white_check_mark:<br>:x: | | | | | | |
| BattleSideDefenseCommand | 受け | | Checks if foes have initiated attack against others. | :white_check_mark: 19<br>:x: | | | | | | |
| BattleSideChainOffenseCommand | 援護 | | | :white_check_mark: 7, 12<br>:x: | | | | | | |
| BattleSideChainDefenseCommand | 救援 | | | :white_check_mark:<br>:x: | | | | | | |
| BattleCountCommand | 総戦闘回数 | | | :white_check_mark:<br>:x: | | | | | | |
| BattleDistanceCommand | 戦闘距離 | | | :white_check_mark: 3, 11-12<br>:x: | | | | | | |
| BattlePinchingCommand | 挟撃中 | | Used exclusively in Pincer Attack. Checks if unit & ally are either above/below or left/right tile of foe. | :white_check_mark: 4-5<br>:x: | | | | | | |
| BattleEscortCommand | 護衛中 | | Used exclusively in Alied Defense. Checks if unit & is between ally & foe. | :white_check_mark: 3<br>:x: | | | | | | |
| BattleArenaCommand | 闘技場中 | | Is `闘技場中 == 0` the same as setting the IgnoreTraial [`Flag`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) | :white_check_mark: 12<br>:x: | | | | | | |
| BattleSceneResultCommand | 攻撃結果 | | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) | :white_check_mark: 9, 11-13<br>:x: | | | | | | |
| TotalResultCommand | 総攻撃結果 | | | :white_check_mark: 12, 18<br>:x: | | | | | | |
| BattleSceneResultMissCommand | ミス | | | :white_check_mark: 9, 11-12<br>:x: | | | | | | |
| BattleSceneResultHitCommand | ヒット | | | :white_check_mark: 9<br>:x: | | | | | | |
| BattleSceneResultCriticalCommand | 必殺 | | | :white_check_mark: 12, 18<br>:x: | | | | | | |
| BattleSceneResultBreakCommand | ブレイク | | | :white_check_mark: 8, 13<br>:x: | | | | | | |
| BattleSceneResultEfficacyCommand | 特効 | | Checks if unit deals effective damage. | :white_check_mark: 12<br>:x: | | | | | | |
| BattleChainAttackCountCommand | チェインアタック回数 | | | :white_check_mark: 6<br>:x: 5 | | | | | | |
| BattleChainGuardCountCommand | チェインガード回数 | | | :white_check_mark:<br>:x: | | | | | | |
| BattleChainAttackDefeatCommand | チェインアタック撃破数 | | | :white_check_mark:<br>:x: | | | | | | |
| UnitAttackCommand | ユニット攻撃力 | | | :white_check_mark: 3, 6-8<br>:x: | | | | | | |
| UnitDefenseCommand | ユニット防御力 | | | :white_check_mark: 7-8<br>:x: | | | | | | |
| AttackCommand | 攻撃力 | | | :white_check_mark: 3, 7<br>:x: | | | | | | |
| DefenseCommand | 防御力 | | | :white_check_mark: 3, 8<br>:x: | | | | | | |
| HitCommand | 命中値 | | Pre calc hit. | :white_check_mark: 3, 5<br>:x: | | | | | | |
| CriticalCommand | 必殺値 | | Pre calc crit. | :white_check_mark: 3<br>:x: | | | | | | |
| SimplePowerCommand | 威力 | | Mid calc. Commonly referred to as true damage when `ActOperations="+;"` & true defense when `ActOperations="-;"`. If unit has + as it's act operations, it usually means they will deal + whatever number is inserted in `ActValues`.<br><br>DamageCommand however has final say in what the damage turns out to be.<br><br>If any `SID` is causing SimplePower to go below 1, even if the minimum is set to 1 in Calculator.xml, enemies will ignore you in Maddening. You'll also need those skills' [`ActOperations="=;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) & have the max [Function](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Math-Functions) & the number 1 in `ActValues`. | :white_check_mark: 3, 5-8, 10<br>:x: 11, 12 | | | | | | |
| SimpleHitCommand | 命中率 | | Post calc hit. Maddening mode enemies will attack if the minimum in Calculator.xml `Param 命中率計算` is 1. | :white_check_mark: 3, 7, 12<br>:x: | | | | | | |
| SimpleCriticalCommand | 必殺率 | | Post calc crit. [`ActOperations="-;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) doesn't affect Command? Instead you can have [`ActOperations="=;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) & subtract it in `ActValues`. | :white_check_mark: 3, 7, 12<br>:x: | | | | | | |
| AvoidCommand | 回避値 | | | :white_check_mark: 3, 5<br>:x: | | | | | | |
| SecureCommand | 必殺回避 | | Affects Dodge. | :white_check_mark: 3<br>:x: | | | | | | |
| ContinuousCommand | 攻撃速度 | | | :white_check_mark: 2, 15<br>:x: | | | | | | |
| HealCommand | 回復 | | | :white_check_mark: 12<br>:x: | | | | | | |
| DamageCommand | ダメージ | | Post calc. Has final say in what the damage will be. If it equals 0, then that means damage will likely be 0.<br><br>Name on its own affects damage taken, usually has [`Action="2"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#action)<br><br>Name with `相手の` prefix, `相手のダメージ`, usually has [`Action="1"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#action) affects damage dealt.<br><br> To disable `SID` that has this as an `ActName`, unit must gain `SID` with higher `Priority.` | :white_check_mark: 11-12<br>:x: | | | | | | |
| BattleTimesCommand | 手番回数 | | Affects Order. | :white_check_mark: 3-6, 11-13, 15<br>:x: 1, 2 | | | | | | |
| ActionCountCommand | 行動回数 | | | :white_check_mark: 3, 5-6<br>:x: | | | | | | |
| AttackCountCommand | 攻撃回数 | | | :white_check_mark: 3, 5-7, 11<br>:x: | | | | | | |
| TotalDamageCommand | 総ダメージ | | | :white_check_mark:<br>:x: | | | | | | |
| TotalOrderCommand | 総手番回数 | | | :white_check_mark: 6-7, 11-12<br>:x: | | | | | | |
| TotalActionCommand | 総行動回数 | | | :white_check_mark: 7, 11<br>:x: | | | | | | |
| TotalAttackCommand | 総攻撃回数 | | | :white_check_mark: 11-12<br>:x: | | | | | | |
| TemporaryCommand | 一時変数 | | Used as a temporary variable. | :white_check_mark: 8, 12, 18<br>:x: | | | | | | |
| SkillIndexCommand | スキル | | | :white_check_mark:<br>:x: | | | | | | |
| UnitSkillCommand | スキル所持 | | There may be a limit to how much you can repeat this in any `Condition` field. If you need to repeat this just have this command check for a dummy skill instead or use the quot role at the top. | :white_check_mark: 0, 3-6, 8-12, 15, 18-19, 24, 27<br>:x: 20-22 | | | | | | |
| SkillCorrectCommand | スキル確率補正 | | This as an `ActName` doesn't affect skills that use ProbabilitySkill that are just [`Flag`s?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) Those being Bonded Shield, Dual Assist(+), Seconds?, Lost & Found. Doesn't affect the chances of skills with GodSkillCorrectCommand as a `Condition`. | :white_check_mark: 3<br>:x: | | | | | | |
| GodSkillCorrectCommand | 神将スキル確率補正 | | | :white_check_mark: 3<br>:x: | | | | | | |
| ProbabilitySkillCommand | スキル確率 | | | :white_check_mark: 0, 3, 6, 8-12 17-18 26-27<br>:x: | | | | | | |
| ProbabilityGodSkillCommand | 神将スキル確率 | | Only used in Divine Pulse(+) in vanilla. | :white_check_mark: 9<br>:x: | | | | | | |
| BlowRatioCommand | 吹き飛ばし率 | | Always set to 100 in vanilla, but can be changed. | :white_check_mark: 3<br>:x: | | | | | | |
| BlowDistanceCommand | 吹き飛ばし距離 | | All that is required is that SimplePower is at least 1. `相手のダメージ` can be 0. If edited, can be inflicted even if unit misses. | :white_check_mark: 3, 10<br>:x: | | | | | | |
| PersonIndexCommand | 個人 | | | :white_check_mark:<br>:x: | | | | | | |
| UnitPersonCommand | 個人判定 | | Checks for PID. | :white_check_mark: 3, 20, 27<br>:x: | | | | | | |
| JobIndexCommand | 兵種 | | | :white_check_mark:<br>:x: | | | | | | |
| UnitJobCommand | 兵種判定 | | Checks which class unit is in, specifically JID. | :white_check_mark: 0, 24<br>:x: | | | | | | |
| UnitGodCommand | 紋章士判定 | | Checks for specific emblem, specifically GID? | :white_check_mark:<br>:x: | | | | | | |
| ReciveAttackCountCommand | 被攻撃累積数 | | Used exclusively in Great Aether Dragon class type version. | :white_check_mark: 7<br>:x: | | | | | | |
| BattleLastTargetCommand | 最終戦闘相手 | | Used in Simple Minded & Charmer. Only checks if regular attack was dealt, does not include engage attacks or chain attacks even if those [`Flag`s](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) were set. | :white_check_mark: 3<br>:x: | | | | | | |
| BattleDeadCommand | 死亡 | | | :white_check_mark:<br>:x: | | | | | | |
| BattleAliveCommand | 生存 | | | :white_check_mark: 17-18<br>:x: | | | | | | |
| BattleReviveCommand | 復活 | | | :white_check_mark:<br>:x: | | | | | | |
| DifficultyCommand | 難易度 | | | :white_check_mark:<br>:x: | | | | | | |
| DifficultyNormalCommand | ノーマル | | | :white_check_mark:<br>:x: | | | | | | |
| DifficultyHardCommand | ハード | | | :white_check_mark:<br>:x: | | | | | | |
| DifficultyLunaticCommand | ルナティック | | | :white_check_mark:<br>:x: | | | | | | |
| GameModeCommand | ゲームモード | | | :white_check_mark:<br>:x: | | | | | | |
| GameModeCasualCommand | カジュアル | | | :white_check_mark:<br>:x: | | | | | | |
| GameModeClassicCommand | クラシック | | | :white_check_mark:<br>:x: | | | | | | |
| VsyncCommand | vsync | | | :white_check_mark:<br>:x: | | | | | | |
| TurnCommand | ターン | | | :white_check_mark: 0, 27<br>:x: | | | | | | |