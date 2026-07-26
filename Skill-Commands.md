> [!NOTE]
> This page is a work in progress. We highly encourage you to edit any Lythos & Cobalt wiki page that could use improvements!

Skill Commands are the basis of skill modification. In simple terms, most, but not all, of these can be put into `Condition`, `GiveCondition`, `SyncConditions` `ActNames` & `ActValues`. This data primarily comes from `triabolical`, so thanks to them for compiling this data. For more detail, check out the [Engage Skill Commands Google Sheet](https://docs.google.com/spreadsheets/d/10csLzRQrtT3fhB7hSSR7oQRxzUdnLFi9LQOj_08lJlQ/edit?gid=0#gid=0).

You can't always copy & paste command names & expect them to work, you should search them in Skill.xml to see how they're written. Not all of these Skill Commands are used but they may be used in other people's edited Skill.xmls so search those too.

There are more skill commands [here.](https://github.com/AraragiHoozuki/FE-Engage-mods/blob/main/SkillActs.yaml)

When a skill command uses `(&quot;Portion_Of_String&quot;)` it will look for whatever ID has that portion of string, it doesn't matter if in it's in the middle of the string. An [example](https://youtu.be/CfZ6_O7IE9Q) of this ingame is Chrom allowing Alfred to chain attack twice when the skill was intended to just activate for Robin.

Many of the below commands can have `相手の` as a prefix to apply the command to the target instead. `相手の` 

:white_check_mark: = Skill Command can be used, :x: = Skill Command can't be used.

For future editors, do not just move `Timings` into other sections, actually check if the skill command can be used in each field, as there are times where a skill commands can work in one field for one `Timing` but not in the other fields.

| Internal Name | Command Name | `相手の` | Notes | [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `Condition` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `GiveCondition` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `SyncConditions` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `ActNames` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `ActValues` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) | `ActValues(cond)` [Timings](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) |
|-|-|-|-|-|-|-|-|-|-|-|
| MoveDistance | 移動距離 |:white_check_mark: | Used exclusively in Momentum[+]. Checks how many tiles unit has moved. | :white_check_mark: 3, 7<br>:x: | :white_check_mark: 24<br>:x: | | | | | |
| MoveCost | 移動コスト | | Used exclusively in Air Raid. Checks for movement cost. | :white_check_mark: 2<br>:x: | | | | | | |
| MoveType | 移動タイプ |:white_check_mark: | Used exclusively in Air Raid. Checks for unit move type, like flying, cavalry, infantry. | :white_check_mark: 2<br>:x: | | | | | | |
| PosX | X | :white_check_mark: | X on its own represents all tiles in the X axis. | :white_check_mark: 2<br>:x: | | | | | | |
| PosZ | Z | :white_check_mark: | Z on its own represents all tiles in the Y axis. | :white_check_mark: 2<br>:x: | | | | | | |
| PosLowX | x | :white_check_mark: | What's the difference between this & non low version? | :white_check_mark:<br>:x: | | | | | | |
| PosLowZ | z | :white_check_mark:| What's the difference between this & non low version? | :white_check_mark:<br>:x: | | | | | | |
| Force | 軍 | :white_check_mark:| Checks what team units are in. | :white_check_mark: 0, 3, 15<br>:x: | | | | | | |
| MapPhase | フェイズ | :white_check_mark:| | :white_check_mark:<br>:x: | | | | | | |
| PhaseCurrent | 自軍 | | | :white_check_mark:<br>:x: | | | | | | |
| PhaseOther | 他軍 | | | :white_check_mark:<br>:x: | | | | | | |
| Gender | 性別 | | | :white_check_mark: 3, 20<br>:x: | | | | | | |
| UnitIdent | 識別子 | :white_check_mark: | Used exclusively in Knightly Escort. | :white_check_mark: 20<br>:x: | | | | | | |
| Level | レベル | :white_check_mark: | | :white_check_mark: 3, 5 <br>:x: | | | | | | |
| InternalLevel | 内部レベル | :white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| JobInternalLevel | 兵種の内部レベル | :white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| TotalLevel | 総レベル | :white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| GodLevel | 神将レベル | :white_check_mark: | | :white_check_mark: 20<br>:x: | | | | | | |
| GodGoodWeapon | 紋章士の得意武器 | :white_check_mark: | | :white_check_mark: 8<br>:x: | | | | | | |
| GodEngaging | エンゲージ中 | :white_check_mark: | | :white_check_mark: 0, 8, 12, 21, 27<br>:x: | | | | | | |
| EngageCount| エンゲージカウント |:white_check_mark: | Affects & checks for charges for Engage Meter. | :white_check_mark: 18, 27<br>:x: | | | | | | |
| EngageCountLimit| エンゲージカウント限界 |:white_check_mark: | Checks for maximum amount of charges Engage Meter can hold. | :white_check_mark: 18, 27<br>:x: | | | | | | |
| Exp | 経験値 |:white_check_mark:| | :white_check_mark:<br>:x: | | | | | | |
| RodExp| 杖経験値 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| GainExp | 取得経験 |:white_check_mark:| | :white_check_mark: 17<br>:x: | | | | | | |
| ExpBattleGiveCount | 与戦闘経験累積数 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| ExpDestroyCount| 撃破経験累積数 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| ExpRodCount | 杖経験取累積数 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| ExpInterferenceCount | 妨害杖経験累積数 | | Affects all staves labeled as Offensive staves [here?](https://fireemblemwiki.org/wiki/Staff#Offensive_staves) | :white_check_mark:<br>:x: | | | | | | |
| ExpDanceCount | 踊り経験累積数 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| GainGold| 取得ゴールド |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| ItemIndex | アイテム | | | :white_check_mark:<br>:x: | | | | | | |
| DropItemRatio | アイテム落下率 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| PickupItem | 拾得アイテム |:white_check_mark: | Lets unit obtain item in quotes. | :white_check_mark: 16-17<br>:x: | | | | | | |
| HP | HP |:white_check_mark: | While HP can be changed to 0 in many [`Timing`s,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing), unit will not disappear until after combat or staff use. | :white_check_mark: 0-1, 3-5, 9, 12, 18, 24-27<br>:x: | | | | | | |
| MaxHP | MaxHP | :white_check_mark: | | :white_check_mark: 0-1, 3-5, 12, 18, 24-27<br>:x: | | | | | | |
| Str | 力 | :white_check_mark: | | :white_check_mark: 2-3, 7-8, 10, 18<br>:x: | | | | | | |
| Tech | 技 | :white_check_mark: | Dexterity. | :white_check_mark: 2-3, 6, 8-9, 12<br>:x: | | | | | | |
| Quick | 速さ | :white_check_mark: | Speed. | :white_check_mark: 2-3, 5, 11<br>:x: | | | | | | |
| Luuk | 幸運 | :white_check_mark: | | :white_check_mark: 0, 2-3, 8-11, 17, 26<br>:x: | | | | | | |
| Def | 守備 | :white_check_mark: | Doesn't consider TerrainDefense? | :white_check_mark: 2-3, 8<br>:x: | | | | | | |
| Magic | 魔力 | :white_check_mark: | | :white_check_mark: 2-3, 7, 8, 10, 18<br>:x: | | | | | | |
| Mdef | 魔防 | :white_check_mark: | Resistance. Doesn't consider TerrainDefense? | :white_check_mark: 2-3<br>:x: | | | | | | |
| Phys | 体格 | :white_check_mark: | Build. | :white_check_mark: 3-7, 22<br>:x: | | | | | | |
| LinkStr | 連動の力 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkTech | 連動の技 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkQuick | 連動の速さ | | | :white_check_mark:<br>:x: | | | | | | |
| LinkLuuk | 連動の幸運 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkDef | 連動の守備 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkMagic | 連動の魔力 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkMdef | 連動の魔防 | | | :white_check_mark:<br>:x: | | | | | | |
| LinkPhys | 連動の体格 | | | :white_check_mark:<br>:x: | | | | | | |
| JobRank| 兵種ランク |:white_check_mark: | Checks if class is a base, special or advanced class. | :white_check_mark: 5<br>:x: | | | | | | |
| OverlapCanRemove | 配置除去可能 | | Checks if terrain unit is in can be removed. | :white_check_mark: 26-27<br>:x: 0-25? | | | | | | |
| TerrainDefense | 地形防御 |:white_check_mark: | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) | :white_check_mark: 3<br>:x: 22 | | | | | | |
| TerrainAvoid | 地形回避 |:white_check_mark: | | :white_check_mark: 3<br>:x: 22 | | | | | | |
| WeaponAvoid | 武器回避 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| WeaponHit | 武器命中 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| WeaponCritical | 武器必殺 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| WeaponSecure | 武器必殺回避 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| WeaponWeight | 武器の重さ |:white_check_mark: | | :white_check_mark: 3<br>:x: | | | | | | |
| WeaponExpend | 武器の消費 |:white_check_mark: | Can't affect weapons with unlimited uses. | :white_check_mark: 3-4, 16-17<br>:x: | | | | | | |
| WeaponEndurance | 武器の耐久値 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| WeaponAttack | 武器攻撃力 |:white_check_mark: | | :white_check_mark: 3, 5, 8, 18<br>:x: | | | | | | |
| WeaponEfficacy | 武器特効 |:white_check_mark: | | :white_check_mark: 8<br>:x: | | | | | | |
| WeaponInteract | 武器相性 |:white_check_mark: | Checks if unit has weapon advantage. | :white_check_mark: 3-5, 11<br>:x: | | | | | | |
| WeaponAttribute | 武器属性 |:white_check_mark:| | :white_check_mark: 8<br>:x: | | | | | | |
| WeaponLevel | 武器レベル |:white_check_mark: | | :white_check_mark: 3<br>:x: | | | | | | |
| WeaponKind | 武器の種類 |:white_check_mark: | | :white_check_mark: 0, 3-5, 8, 10-12<br>:x: | | | | | | |
| RodType | 杖の種類 |:white_check_mark: | | :white_check_mark: 3<br>:x: | | | | | | |
| AttackAttribute | 攻撃属性 |:white_check_mark: | | :white_check_mark: 3, 8, 12<br>:x: | | | | | | |
| BattleStyle | 戦闘スタイル |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| SupportHit | 支援命中 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| SupportAvoid | 支援回避 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| SupportCritical | 支援必殺 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| SupportSecure | 支援必殺回避 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| SupportLevel | 支援レベル |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| RangeUnitCount | 周囲のユニット数 |:white_check_mark: | | :white_check_mark: 0, 3, 24<br>:x: | | | | | | |
| RangeFriendCount | 周囲の味方数 |:white_check_mark: | | :white_check_mark: 0, 3, 5, 12, 18, 20, 27<br>:x: | | | | | | |
| RangeEnemyCount | 周囲の敵数 |:white_check_mark: | | :white_check_mark: 0, 3, 21, 24<br>:x: | | | | | | |
| FixedFriendCount | 行動済みの味方数 |:white_check_mark: | Checks if allies have acted. | :white_check_mark: 3<br>:x: | | | | | | |
| FixedEnemyCount | 行動済みの敵数 |:white_check_mark: | Checks if foes have acted. | :white_check_mark:<br>:x: | | | | | | |
| RangeGenderCount | 周囲の性別数 |:white_check_mark: | | :white_check_mark: 20<br>:x: | | | | | | |
| AroundGenderCount | 周囲の隣接男女数 |:white_check_mark: | | :white_check_mark: 3<br>:x: | | | | | | |
| UnitAroundCount | 隣接ユニット数 |:white_check_mark: | | :white_check_mark: 5<br>:x: | | | | | | |
| RelianceAroundTotal | 隣接支援合計値 |:white_check_mark: | | :white_check_mark: 3<br>:x: | | | | | | |
| BattleSide | 立場 |:white_check_mark:| Checks for others for specific battle parameters. | :white_check_mark: 7, 12, 19<br>:x: | | | | | | |
| BattleSideOffense | 攻め | | Opposite as below? | :white_check_mark:<br>:x: | | | | | | |
| BattleSideDefense| 受け | | Checks if foes have initiated attack against others. | :white_check_mark: 19<br>:x: | | | | | | |
| BattleSideChainOffense | 援護 | | | :white_check_mark: 7, 12<br>:x: | | | | | | |
| BattleSideChainDefense | 救援 | | | :white_check_mark:<br>:x: | | | | | | |
| BattleCount | 総戦闘回数 | | | :white_check_mark:<br>:x: | | | | | | |
| BattleDistance | 戦闘距離 | | | :white_check_mark: 3, 11-12<br>:x: | | | | | | |
| BattlePinching | 挟撃中 | | Used exclusively in Pincer Attack. Checks if unit & ally are either above/below or left/right tile of foe. | :white_check_mark: 4-5<br>:x: | | | | | | |
| BattleEscort | 護衛中 | | Used exclusively in Alied Defense. Checks if unit & is between ally & foe. | :white_check_mark: 3<br>:x: | | | | | | |
| BattleArena | 闘技場中 | | Is `闘技場中 == 0` the same as setting the IgnoreTraial [`Flag`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) | :white_check_mark: 12<br>:x: | | | | | | |
| BattleSceneResult | 攻撃結果 | | Name can't have `相手の` as a prefix? Instead, have [`Action="2"`?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Action) | :white_check_mark: 9, 11-13<br>:x: | | | | | | |
| TotalResultCommand | 総攻撃結果 | | | :white_check_mark: 12, 18<br>:x: | | | | | | |
| BattleSceneResultMiss | ミス | | | :white_check_mark: 9, 11-12<br>:x: | | | | | | |
| BattleSceneResultHit | ヒット | | | :white_check_mark: 9<br>:x: | | | | | | |
| BattleSceneResultCritical | 必殺 | | | :white_check_mark: 12, 18<br>:x: | | | | | | |
| BattleSceneResultBreak | ブレイク | | | :white_check_mark: 8, 13<br>:x: | | | | | | |
| BattleSceneResultEfficacy | 特効 | | Checks if unit deals effective damage. | :white_check_mark: 12<br>:x: | | | | | | |
| BattleChainAttackCount | チェインアタック回数 | | | :white_check_mark: 6<br>:x: 5 | | | | | | |
| BattleChainGuardCount | チェインガード回数 | | | :white_check_mark:<br>:x: | | | | | | |
| BattleChainAttackDefeat | チェインアタック撃破数 | | | :white_check_mark:<br>:x: | | | | | | |
| UnitAttack | ユニット攻撃力 |:white_check_mark: | | :white_check_mark: 3, 6-8<br>:x: | | | | | | |
| UnitDefense | ユニット防御力 |:white_check_mark: | | :white_check_mark: 7-8<br>:x: | | | | | | |
| Attack | 攻撃力 |:white_check_mark: | | :white_check_mark: 3, 7<br>:x: | | | | | | |
| Defense | 防御力 |:white_check_mark: | | :white_check_mark: 3, 8<br>:x: | | | | | | |
| Hit | 命中値 | | Pre calc hit. | :white_check_mark: 3, 5<br>:x: | | | | | | |
| Critical | 必殺値 | | Pre calc crit. | :white_check_mark: 3<br>:x: | | | | | | |
| SimplePower | 威力 |:white_check_mark: | Mid calc. Commonly referred to as true damage when `ActOperations="+;"` & true defense when `ActOperations="-;"`. If unit has + as it's act operations, it usually means they will deal + whatever number is inserted in `ActValues`.<br><br>DamageCommand however has final say in what the damage turns out to be.<br><br>If any `SID` is causing SimplePower to go below 1, even if the minimum is set to 1 in Calculator.xml, enemies will ignore you in Maddening. You'll also need those skills' [`ActOperations="=;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) & have the max [Function](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Common-Math-Functions) & the number 1 in `ActValues`. | :white_check_mark: 3, 5-8, 10<br>:x: 11, 12 | | | | | | |
| SimpleHit | 命中率 |:white_check_mark: | Post calc hit. Maddening mode enemies will attack if the minimum in Calculator.xml `Param 命中率計算` is 1. | :white_check_mark: 3, 7, 12<br>:x: | | | | | | |
| SimpleCritical | 必殺率 |:white_check_mark: | Post calc crit. [`ActOperations="-;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) doesn't affect Command? Instead you can have [`ActOperations="=;"`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Operation) & subtract it in `ActValues`. | :white_check_mark: 3, 7, 12<br>:x: | | | | | | |
| Avoid | 回避値 |:white_check_mark: | | :white_check_mark: 3, 5<br>:x: | | | | | | |
| Secure | 必殺回避 |:white_check_mark: | Affects Dodge. | :white_check_mark: 3<br>:x: | | | | | | |
| Continuous | 攻撃速度 |:white_check_mark: | | :white_check_mark: 2, 15<br>:x: | | | | | | |
| Heal | 回復 |:white_check_mark: | | :white_check_mark: 12<br>:x: | | | | | | |
| Damage| ダメージ |:white_check_mark: | Post calc. Has final say in what the damage will be. If it equals 0, then that means damage will likely be 0.<br><br>Name on its own affects damage taken, usually has [`Action="2"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#action)<br><br>Name with `相手の` prefix, `相手のダメージ`, usually has [`Action="1"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#action) affects damage dealt.<br><br> To disable `SID` that has this as an `ActName`, unit must gain `SID` with higher `Priority.` | :white_check_mark: 11-12<br>:x: | | | | | | |
| BattleTimes | 手番回数 |:white_check_mark: | Affects Order. | :white_check_mark: 3-6, 11-13, 15<br>:x: 1, 2 | | | | | | |
| ActionCount | 行動回数 |:white_check_mark: | | :white_check_mark: 3, 5-6<br>:x: | | | | | | |
| AttackCount | 攻撃回数 |:white_check_mark: | | :white_check_mark: 3, 5-7, 11<br>:x: | | | | | | |
| TotalDamage | 総ダメージ |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| TotalOrder| 総手番回数 |:white_check_mark: | | :white_check_mark: 6-7, 11-12<br>:x: | | | | | | |
| TotalAction | 総行動回数 |:white_check_mark: | | :white_check_mark: 7, 11<br>:x: | | | | | | |
| TotalAttack | 総攻撃回数 |:white_check_mark: | | :white_check_mark: 11-12<br>:x: | | | | | | |
| Temporary | 一時変数 |:white_check_mark: | Used as a temporary variable. | :white_check_mark: 8, 12, 18<br>:x: | | | | | | |
| SkillIndex | スキル | | | :white_check_mark:<br>:x: | | | | | | |
| UnitSkill | スキル所持 |:white_check_mark: | There may be a limit to how much you can repeat this in any `Condition` field. If you need to repeat this just have this command check for a dummy skill instead or use the quot role at the top. | :white_check_mark: 0, 3-6, 8-12, 15, 18-19, 24, 27<br>:x: 20-22 | | | | | | |
| SkillCorrect | スキル確率補正 | | This as an `ActName` doesn't affect skills that use ProbabilitySkill that are just [`Flag`s?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) Those being Bonded Shield, Dual Assist(+), Seconds?, Lost & Found. Doesn't affect the chances of skills with GodSkillCorrectCommand as a `Condition`. | :white_check_mark: 3<br>:x: | | | | | | |
| GodSkillCorrect | 神将スキル確率補正 |:white_check_mark: | | :white_check_mark: 3<br>:x: | | | | | | |
| ProbabilitySkill | スキル確率 |:white_check_mark: | | :white_check_mark: 0, 3, 6, 8-12 17-18 26-27<br>:x: | | | | | | |
| ProbabilityGodSkill | 神将スキル確率 |:white_check_mark: | Only used in Divine Pulse(+) in vanilla. | :white_check_mark: 9<br>:x: | | | | | | |
| BlowRatio | 吹き飛ばし率 |:white_check_mark: | Always set to 100 in vanilla, but can be changed. | :white_check_mark: 3<br>:x: | | | | | | |
| BlowDistance | 吹き飛ばし距離 |:white_check_mark: | All that is required is that SimplePower is at least 1. `相手のダメージ` can be 0. If edited, can be inflicted even if unit misses. | :white_check_mark: 3, 10<br>:x: | | | | | | |
| PersonIndex | 個人 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| UnitPerson | 個人判定 |:white_check_mark: | Checks for PID. | :white_check_mark: 3, 20, 27<br>:x: | | | | | | |
| JobIndex | 兵種 | | | :white_check_mark:<br>:x: | | | | | | |
| UnitJob | 兵種判定 |:white_check_mark: | Checks which class unit is in, specifically JID. | :white_check_mark: 0, 24<br>:x: | | | | | | |
| UnitAttribute | ユニット属性 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| UnitGod | 紋章士判定 |:white_check_mark: | Checks for specific emblem, specifically GID? | :white_check_mark:<br>:x: | | | | | | |
| ReciveAttackCount | 被攻撃累積数 |:white_check_mark: | Used exclusively in Great Aether Dragon class type version. | :white_check_mark: 7<br>:x: | | | | | | |
| BattleLastTarget | 最終戦闘相手 |:white_check_mark: | Used in Simple Minded & Charmer. Only checks if regular attack was dealt, does not include engage attacks or chain attacks even if those [`Flag`s](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Flag) were set. | :white_check_mark: 3<br>:x: | | | | | | |
| BattleDeadCommand | 死亡 | :white_check_mark:| | :white_check_mark:<br>:x: | | | | | | |
| BattleAliveCommand | 生存 |:white_check_mark: | | :white_check_mark: 17-18<br>:x: | | | | | | |
| BattleReviveCommand | 復活 |:white_check_mark: | | :white_check_mark:<br>:x: | | | | | | |
| DifficultyCommand | 難易度 | | | :white_check_mark:<br>:x: | | | | | | |
| GameModeCommand | ゲームモード | | | :white_check_mark:<br>:x: | | | | | | |
| VsyncCommand | vsync | | | :white_check_mark:<br>:x: | | | | | | |
| TurnCommand | ターン | | | :white_check_mark: 0, 27<br>:x: | | | | | | |


## Skill Enum Values
These following commands return a specific value when used. Often used to check for equality/inequality with other commands.
| Class Name | Command Name | Value | Description |
|-|-|-|-|
| DifficultyNormalCommand | ノーマル | 0 | Normal Game Difficulty
| DifficultyHardCommand | ハード | 1 | Hard Game Difficulty
| DifficultyLunaticCommand | ルナティック | 2 | Maddening Game Difficulty
| GameModeClassicCommand | クラシック | 0 | Classic Mode
| GameModeCasualCommand | カジュアル | 1 | Casual Mode
| Force1st | １軍 | 0 | Player Team.
| Force2nd | ２軍 | 1 | Enemy Team.
| Force3rd | ３軍 | 2 | Ally/Enemy 2 Team.  
| WeaponLevelS | Ｓ | 5 | Weapon Rank S |
| WeaponLevelA | Ａ | 4 | Weapon Rank A |
| WeaponLevelB | Ｂ | 3 | Weapon Rank B |
| WeaponLevelC | Ｃ | 2 | Weapon Rank C |
| WeaponLevelD | Ｄ | 1 | Weapon Rank D |
| ItemKindSword | 剣 | 1| Weapon Kind|
| ItemKindLance | 槍 | 2| Weapon Kind|
| ItemKindAxe | 斧 | 3| | Weapon Kind|
| ItemKindBow | 弓 | 4| | Weapon Kind|
| ItemKindDagger | 短剣 | 5| Weapon Kind|
| ItemKindMagic | 魔道書 | 6| Weapon Kind|
| ItemKindRod | 杖 | 7| Weapon Kind|
| ItemKindFist | 拳 | 8| Weapon Kind|
| ItemKindSpecial| 特殊 | 9| Weapon Kind|
| RodTypeBasic | 基本杖 | 1| |
| RodTypeHeal | 回復杖 | 2| |
| RodTypeInterference | 妨害杖 | 3| |
| HorseAttribute | 騎馬属性 | 2 | Cavalry Effectiveness
| HeavyAttribute | 重装属性 | 4 | Armored Effectiveness
| FlyAttribute| 飛行属性 | 8 | Flier Effectiveness
| DragonAttribute| 竜族属性 | 16 | Dragon Effectiveness 
| EvilAttribute| 邪竜属性 | 32 | Fell Dragon Effectiveness
| MorphAttribute| 異形属性 | 64 | Corrupted Effectiveness
| NoneClassType | スタイル無し | 0| |
| BackupClassType | 連携スタイル | 1| |
| CavalryClassType | 騎馬スタイル | 2| |
| CovertClassType | 隠密スタイル | 3| |
| ArmoredClassType | 重装スタイル | 4| |
| FlierClassType | 飛行スタイル | 5| |
| MysticalClassType | 魔法スタイル | 6 | |
| QiAdeptClassType | 気功スタイル | 7 | |
| DragonClassType | 竜族スタイル | 8| |
| PhysicalAttribute | 物理属性 | 1| |
| MagicAttribute | 魔法属性 | 2| |
| NoneAttribute | 無属性 |0| |
| FireAttribute | 炎属性 | 1| |
| ThunderAttribute | 雷属性 | 2| |
| WindAttribute | 風属性 | 3| |
| IceAttribute | 氷属性 | 4| |
| LightAttribute | 光属性 | 5| |
| DarkAttribute | 闇属性 | 6| |
| WalkAttribute | 歩行属性 | 1| |
| Good | 有利 |1 | Weapon advantage. |
| Bad | 不利 |2 | Weapon disadvantage. |
| GenderMale | 男性 | 1| |
| GenderFemale | 女性| 2| |
| JobRankLow | 下級職 |0| Base Class|
| JobRankHigh| 上級職 |1| Promoted or Advanced Class|
