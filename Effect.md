[String] The effect that is displayed when the skill is active during a battle. Controls visual/sound effects for the skill, which can play on skill activation, shoot and hit. These are controlled in effect.xml, which you can modify to create your own ‘custom’ (to an extent) effects. General, Synchro & Engage effects differences unknown. While many Effects are unused in Skill.xml, they can all be used in it. They likely can't be used with all [`Timing`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing)s. Can also be used in [Chapter scripts.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)

Table of existing skill effects from Effect.xml (Translations are from [DeepL.)](https://www.deepl.com/en/translator)

[Linked](https://vimeo.com/1115247180) is a video showcasing some of these `Effect`s outside of combat. Video made using entries from
[Test Skill Effects.zip](https://github.com/user-attachments/files/23143375/Test.Skill.Effects.zip). Zip is incomplete, you'll have to add/match the entries to a proper Job.xml & Skill.xml.

:white_check_mark: = Effect can be played, :x: = Effect can't be played

> [Test Effects With Support Commands.zip](https://github.com/user-attachments/files/31484488/Test.Effects.With.Support.Commands.zip)<br>
> description: Player Team units inherently have 298 new Support Commands, each assigned a unique effect. Player Team units never lose action. Help text names are Deep L translations or author given names. Made to test effects. Expect funkiness out of the box.

https://github.com/user-attachments/assets/7718fc17-6b10-4346-91a7-06ffb565471f

The chart below will be tucked away in a Details probably, & the new one will be made using the attached zip above.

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

With just XML edits, if you're trying to get Hit Effects to play when you hit others but only when your skill procs, see this example taken from [Bonded Legacy](https://gamebanana.com/mods/640281) then edited.

[Remember.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#the-data-blocks-in-this-page-will-only-show-the-fields-you-need-to-set-values-for-but-all-skills-require-all-fields)

```xml
<Sid="SID_PrivateSkill_TharjaAwakening_1" Name="MSID_PrivateSkill_TharjaAwakening" Help="MSID_H_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="1" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_1;" Effect="毒ヒットスキル" InheritanceCost="39" />
<Sid="SID_PrivateSkill_TharjaAwakening_2" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="2" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_2;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_PrivateSkill_TharjaAwakening_3" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="3" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_3;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_PrivateSkill_TharjaAwakening_4" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="4" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_4;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_PrivateSkill_TharjaAwakening_5" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="5" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_5;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_PrivateSkill_TharjaAwakening_6" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="6" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_6;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_PrivateSkill_TharjaAwakening_7" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="7" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_7;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_PrivateSkill_TharjaAwakening_8" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="8" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_8;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_PrivateSkill_TharjaAwakening_9" Name="MSID_PrivateSkill_TharjaAwakening" IconLabel="執着" Priority="9" Timing="10" Action="1" Condition="スキル確率( 技 * 2 ) &amp;&amp; (MaxHP - HP) &gt; 1" ActNames="威力;" ActOperations="+;" ActValues="(MaxHP - HP) / 2;" GiveSids="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_9;" Effect="毒ヒットスキル" InheritanceCost="1" />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_1" Priority="1" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_1;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_1" Priority="2" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_2;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_2" Priority="3" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_2;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_2" Priority="4" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_3;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_3" Priority="5" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_3;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_3" Priority="6" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_4;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_4" Priority="7" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_4;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_4" Priority="8" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_5;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_5" Priority="9" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_5;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_5" Priority="10" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_6;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_6" Priority="11" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_6;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_6" Priority="12" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_7;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_7" Priority="13" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_7;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_7" Priority="14" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_8;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_8" Priority="15" Timing="11" Action="2" GiveTarget="1" GiveSids="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_8;" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
<Sid="SID_Remove_IfFoeHit_FoeCoveredIn_PoisonEffect_8" Priority="16" Timing="12" GiveSids="SID_PrivateSkill_TharjaAwakening_9;" Flag="1" InheritanceCost="1"  />
<Sid="SID_IfFoeHit_FoeCoveredIn_PoisonEffect_9" Priority="17" Timing="11" Action="2" Flag="1" Effect="毒ヒットスキル" InheritanceCost="1"  />
```

Since it's just XML edits, we are forced to have these many `SID`s, because...

The top 9 `SID`s have `Timing="10"` to show that is the latest `Timing` you can use if you want your effect to show during first proc hit & beyond.

You're not able to `RemoveSIDs` during battle, but we can `GiveSids` with higher priorites to disable opponent skills.

`SID`s given in battle are permanent just for the battle, if [`Cycle="0"`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Cycle)

During battle, if an SID `GiveSids` once, it can no longer give any more SIDs.

Units are able to perform a maximum of 9 atttacks in vanilla by using [Lodestar Rush](https://fireemblemwiki.org/wiki/Lodestar_Rush) while in the Dragon class type.

Unique sets consisting 3 `SID`s are required for each attack, -1 for the last attack. 3*9-1=26.

A proc skill which gives other unit poison hit effect.<br>
A skill that plays the poison hit effect while hit while giving self the `SID` that overrides the poison hit effect skill.<br>
A skill that gives foe the proc skill again but with higher `Priority` in the 1-50 range so the proc doesn't stack with itself & to restart the chain.