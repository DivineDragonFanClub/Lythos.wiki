This page covers flags and enums used in Engage's XML data files. Flags & Enums related to [characters,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character) [classes,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class) [emblems](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem) & eventually [items](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item) are described in more detail in their respective guides.

`Enums` are a set of named values, that each of values represented by number (starting from 0). They represent a unique state and cannot be combined. 

`Flags` are several true/false values that are represented by a single number. Each flag is a power of 2 that marks a condition/state to be `true`. You can combine multiple flags by adding the values together if multiple conditions are true.

> For example: Rosado's starting weapon proficiencies of `Lance` and `Axe` would be `12` (`4` + `8`) for his Person entry for the `Aptitude` field. This will mark Rosado having both innate `Lance` and `Axe` proficiencies as a result.

> [!TIP]
> Since each flag is a power of 2, you can quickly add all preceding flags by doubling the last value and subtracting one.
> If wanted to have someone with all weapon proficiencies, the resulting flag would be `1023` (multiplying 512 by 2 and subtracting 1).

# Common Flags/Enums
<details>

<summary><code>WeaponMask</code> - used for weapon proficiencies (<code>Aptitude</code> and <code>SubAptitude</code>) in <code>PersonData</code> and weapon restrictions (<code>WeaponProhibit</code>) in <code>SkillData</code>.</summary>

```csharp
public WeaponMask.Flag 
{
    None = 1,
    Sword = 2,
    Lance = 4,
    Axe = 8,
    Bow = 16,
    Dagger = 32,
    Magic = 64,
    Rod = 128,
    Fist = 256,
    Special = 512,
}
```
</details>

<details>
<summary><code>PersonData.Attrs/JobData.Attrs/SkillData.Efficacy</code> - The effectiveness flags. <code>SkillData.EfficacyValue</code> is the effectiveness weapon might multiplier.</summary>

```csharp
public PersonData.Attrs
{
	 None = 0, 
	 Walk = 1, 	 	 // Infantry
	 Horse = 2, 	 	 // Cavalry 
	 Heavy = 4, 	 	 // Armored
	 Fly = 8, 	 	 // Flier
	 Dragon = 16, 
	 Evil = 32, 	 	 // Fell Dragon
	 Morph = 64, 	 	 // Corrupted
	 Mediuth = 128, 	 // Marth
	 Duma = 256, 	 	 // Celica
	 Loptous = 512, 	 // Sigurd
	 Veld = 1024, 	 	 // Leif
	 Idenn = 2048, 	 	 // Roy
	 Nergal = 4096, 	 // Lyn
	 Fodeth = 8192, 	 // Eirika
	 Ashnard = 16384, 	 // Ike
	 Astarte = 32768, 	 // Micaiah
	 Gimle = 65536, 	 // Lucina
	 Hydra = 131072, 	 // Corrin
	 Nemesis = 262144, 	 // Byleth
}
```
</details>

# ItemData

<details>
<summary>Kinds</summary>

```csharp
public ItemData.Kinds
    {
        None = 0,
        Sword = 1,
        Lance = 2,
        Axe = 3,
        Bow = 4,
        Dagger = 5,
        Magic = 6,
        Rod = 7,
        Fist = 8,
        Special = 9,
        Tool = 10,
        Shield = 11,
        Accessory = 12,
        Precious = 13,
        RefineIron = 14,
        RefineSteel = 15,
        RefineSilver = 16,
        PieceOfBond = 17,
        Gold = 18,
        Num = 19,
        WeaponNum = 10
    }
```
</details>

<details>
<summary>Use Types/Add Types</summary>

```csharp
public ItemData.UseTypes
{
	None = 0,
	Attack = 1,			// Weapon
	Heal = 2,			// Heal staves
	RestHeal = 3,			// Great Sacrifice / Fortify+
	Revive = 4,			// Unused
	Warp = 5,
	Rescue = 6,
	EngageAdd = 7,			// Restores Engage meter
	Rewarp = 8,
	Freeze = 9,
	Sleep = 10,			// Unused
	Silence = 11,
	Charm = 12,			// Unused
	Berserk = 13,			// Unused	
	Weakness = 14,			// Unused
	Again = 15,			// Goddess Dance effect / Anew Staff
	Torch = 16,			// Illume Staff
	Food = 17,			// Unused	
	Rest = 18,			// Restore
	SightUp = 19,			// Torch
	WeaponLevelUp = 20,		// Unused. Most likely an Arms Scroll type of item effect.
	GrowUp = 21,			// Stat Boosters
	Enhance = 22,			// Stat Tonics
	CCMaster = 23,			// Master Seal
	CCChange = 24,			// Second Seal
	CCExtra = 25,			// Unused
	Creation = 26,			// Obstruct Staff
	Draw = 27,			// Entrap
	GainExp = 28,			// Unused but implemented. Unit gains Exp
	Stun = 29,			// Fracture Staff
	Detox = 30,			// Antitoxin
	GiveSkill = 31,			// Gives ItemData.GiveSkills to unit
	Foodstuff = 32,
	Gift = 33,
	Material = 34,
	FishingRod = 35,
	Bless = 36,
	BlessRest = 37,
	BlessPlus = 38,
	BlessRestPlus = 39,		// Tiki's Divine Blessing+ Engage Effect (Staff Effect)
	CCEnchant = 40,			// Allows units to class change into Enchanter
	CCGunner = 41,			// Allows units to class change into Mage Cannoneer
	GainSkillPoint = 42,		// SP Gain. Amount of SP gain is 10 x ItemData.Power
}
```
</details>

<details>
<summary>WeaponAttrs</summary>

```csharp
public WeaponAttrs
    {
        None = 0,
        Fire = 1,
        Thunder = 2,
        Wind = 3,
        Ice = 4,
        Light = 5,
        Dark = 6
    }
```
</details>

<details>
<summary>Rod Types</summary>

```csharp
public ItemData.RodTypes
{
	None = 0;
	Basic = 1;
	Heal = 2;
	Interference = 3;
}
```
</details>

<details>
<summary>Add Targets</summary>

```csharp
public ItemData.AddTargets
{
	None = 0;
	Self = 1;
	Around = 2;
	Whole = 3;
}
```
</details>

<details>
<summary>Flags</summary>

```csharp
public ItemData.Flags
{
	Rarity = 1,
	NotTrade = 2,
	CanUse = 4,
	OnlyChapter = 8,
	OnlyEnemy = 16,
	OnlyMale = 32,
	OnlyFemale = 64,
	Engage = 128,
	IgnoreWeaponLevel = 256,
	Unpublic = 512,
	NotEntrust = 1024,
	InvertInteract = 2048,
	Download = 4096,
	KeyDoor = 8192,
	KeyTreasureBox = 16384,
	AIUnequipable = 32768,
	ReverseAttribute = 65536,
	LunchBox = 131072,
	SimpleHelp = 262144,
	RangeTarget = 524288,
	IgnoreCombat = 1048576,
	ForcedCombat = 2097152,
	Bless = 16777216,
	Breath = 33554432,
	Dragon = 67108864,
	Bullet = 134217728,
}
```
</details>

<details>
<summary>Interaction Data Flags</summary>

May not exist as a data type. This is set in Item xml, but in a different sheet than the above flags, in the `相性` sheet. For every weapon flag set will break that weapon, in phase unit can initiate in. Reverse means that the weapon has the Invert Weapon Triangle Flag enabled. The [WeaponInteractCommand down to BadCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) checks for these flags.
```
1 - None
2 - Sword
4 - Lance
8 - Axe
16 - Bow
32 - Knife
64 - Tome
128 - Staff
256 - Arts
512 - Special
1024 - Reverse None
2048 - Reverse Sword
4096 - Reverse Lance
8192 - Reverse Axe
16384 - Reverse Bow
32768 - Reverse Knife
65536 - Reverse Tome
131072 - Reverse Staff
262144 - Reverse Arts
524288 - Reverse Special
```
</details>

# JobData

<details>
<summary>Flags</summary>

```csharp
public JobData.Flags
{
	CanCC = 1,		// Allows unit to class change to this class. Must be the unit's default class in PersonData
	AnyoneCC = 2,		// Any unit can class change into this class.
	FemaleOnly = 4,		// Female gender-locked class
	EncountMap = 8,		// Class can be used in skrimishes
}
```
</details>

<details>
<summary>Ranks</summary>

```csharp
public JobData.Rank
{
	Low = 0,		// Base Class if JobData.MaxLevel is 20, Special Class if JobData.MaxLevel is greater than 20
	High = 1,		// Promoted or Advanced Class
}
```
</details>

<details>
<summary><code>JobData.MoveType</code> determines the general terrain cost of the class.</summary>

```csharp
public JobData.MoveTypes
{
	None = 0,		
	Foot = 1,		
	Horse = 2,		
	Fly = 3,
	Dragon = 4,
	Pad = 5,
}
```
</details>

# PersonData

<details>
<summary>Flags</summary>

```csharp
public PersonData.Flags
{
	CandidateForFriend = 1,		// Supportable? idk
	BelongName = 2,
	Talent = 4,
	IgnoreJobSkilLRemove = 8,
	DarkWarp = 16,			
	DressReverse = 32,		// Makes the character use the opposite gender's clothing
	SimpleUI = 64,			// Character info on map UI is hidden, used for Chapter 22 Emblems
	DerivedHero = 128,		// Allows the character to use the Player's inputted name
	SummonWarp = 256, 		
}
```
</details>

<details>
<summary><code>PersonData.ExistDieTiming</code> controls when the character can die (defeated with a death quote). Paired with <code>PersonData.ExistDieCid</code> to specify the earliest chapter the character can die.</summary>

```csharp
public PersonData.ExistDieTiming
{
	None = 0,
	Begin = 1,			// Character can die at the start of the chapter
	End = 2,			// Character can die at the end of the chapter
	Chapter = 3,			// Unused - During the chapter?
	Eternal = 4,			
}
```
</details>

<details>
<summary>Countrys</summary>

```csharp
public PersonData.Country
{
	Free = 0,
	Lithos = 1,
	Filene = 2,
	Brodia = 3,
	Ircion = 4,
	Solum = 5,
	Gradlon = 6,
}
```
</details>

<details>
<summary>Summon Colors</summary>

```csharp
public PersonData.Colors
{
	None = 0, // Colorless
	Red = 1,
	Green = 2,
	Blue = 3,
}
```
</details>

<details>
<summary>Summon Ranks</summary>

```csharp
public PersonData.Ranks
{
	None = 0;
	Rank1 = 1; // 3 stars
	Rank2 = 2; // 4 stars
	Rank3 = 3; // 5 stars
}
```
</details>

# The Rest
<details>

# AchieveData

<details>
<summary>Kinds, in code they are Japanese.</summary>

```csharp
public AchieveData.Kinds
{
	無し = 0;
	章クリア = 1;
	外伝クリア = 2;
	戦闘回数 = 3;
	杖回数 = 4;
	支援会話 = 5;
	支援会話Ｂ = 6;
	支援会話Ａ = 7;
	支援会話Ｓ = 8;
	一般兵撃破 = 9;
	異形兵撃破 = 10;
	蛮族撃破 = 11;
	プレイ時間 = 12;
	遭遇戦 = 13;
	共に進軍 = 14;
	必殺技 = 15;
	エンゲージ = 16;
	エンゲージ技 = 17;
	攻撃回避 = 18;
	チェインガード = 19;
	チェインアタック = 20;
	チェイン人数 = 21;
	ブレイク = 22;
	スマッシュ = 23;
	ミニゲーム = 24;
	指輪精製 = 25;
	指輪合成 = 26;
	指輪獲得Ｃ = 27;
	指輪獲得Ｂ = 28;
	指輪獲得Ａ = 29;
	指輪獲得Ｓ = 30;
	指輪磨き = 31;
	フィレネ投資 = 32;
	ブロディア投資 = 33;
	イルシオン投資 = 34;
	ソルム投資 = 35;
	投資完了 = 36;
	投資合計 = 37;
	料理製作 = 38;
	料理Ｇ = 39;
	料理Ｆ = 40;
	料理Ｅ = 41;
	料理Ｄ = 42;
	料理Ｃ = 43;
	料理Ｂ = 44;
	料理Ａ = 45;
	料理Ｓ = 46;
	料理ＳＳ = 47;
	寝る = 48;
	起床Ｃ = 49;
	起床Ｂ = 50;
	起床Ａ = 51;
	起床Ｓ = 52;
	仲間バトル = 53;
	仲間バトル勝利 = 54;
	紋章士バトル = 55;
	紋章士バトル勝利 = 56;
	武器購入 = 57;
	武器剣購入 = 58;
	武器槍購入 = 59;
	武器斧購入 = 60;
	武器弓購入 = 61;
	武器短剣購入 = 62;
	武器魔法購入 = 63;
	武器拳購入 = 64;
	武器売却 = 65;
	道具購入 = 66;
	道具売却 = 67;
	杖購入 = 68;
	アクセサリ購入 = 69;
	着せ替え = 70;
	錬成 = 71;
	錬成剣 = 72;
	錬成槍 = 73;
	錬成斧 = 74;
	錬成弓 = 75;
	錬成短剣 = 76;
	錬成魔法 = 77;
	錬成拳 = 78;
	紋章を刻む = 79;
	通信対戦 = 80;
	通信対戦勝利 = 81;
	リレーバトル = 82;
	リレーバトル勝利 = 83;
	連戦１ = 84;
	連戦２ = 85;
	連戦３ = 86;
	連戦４ = 87;
	連戦５ = 88;
	連戦６ = 89;
	Pクラスチェンジ = 90;
	P腕立て伏せノーマル = 91;
	P腕立て伏せハード = 92;
	P腕立て伏せエキスパート = 93;
	P腕立て伏せマッスル = 94;
	P腹筋ノーマル = 95;
	P腹筋ハード = 96;
	P腹筋エキスパート = 97;
	P腹筋マッスル = 98;
	Pスクワットノーマル = 99;
	Pスクワットハード = 100;
	Pスクワットエキスパート = 101;
	Pスクワットマッスル = 102;
	Pドラゴンシューターノーマル = 103;
	Pドラゴンシューターハード = 104;
	Pドラゴンシューターエキスパート = 105;
	P釣り小魚用竿回数 = 106;
	P釣り頑丈竿回数 = 107;
	P釣り万能竿回数 = 108;
	P指輪磨き紋章士別 = 109;
	P連戦１挑戦数 = 110;
	P連戦２挑戦数 = 111;
	P連戦３挑戦数 = 112;
	P連戦４挑戦数 = 113;
	P連戦５挑戦数 = 114;
	P連戦６挑戦数 = 115;
	P連戦１クリア数 = 116;
	P連戦２クリア数 = 117;
	P連戦３クリア数 = 118;
	P連戦４クリア数 = 119;
	P連戦５クリア数 = 120;
	P連戦６クリア数 = 121;
	Pリレーバトル１開始数 = 122;
	Pリレーバトル２開始数 = 123;
	Pリレーバトル３開始数 = 124;
	Pリレーバトル４開始数 = 125;
	Pリレーバトル５開始数 = 126;
	Pリレーバトル６開始数 = 127;
	Pリレーバトル引き継ぎ数 = 128;
	P対戦お手軽総数 = 129;
	P対戦お手軽勝利数 = 130;
	P対戦お手軽失敗数 = 131;
	P対戦本格総数 = 132;
	P対戦本格勝利数 = 133;
	P対戦本格失敗数 = 134;
	P対戦本格防御勝利数 = 135;
	P対戦本格防御失敗数 = 136;
	Num = 137;
}
```
</details>

<details>
<summary>Kinds, translated via <a href="https://www.deepl.com/en/translator">DeepL.</a></summary>

```csharp
public AchieveData.Kinds
{
	None = 0;
	Chapter Cleared = 1;
	Side Story Cleared = 2;
	Battles Fought = 3;
	Staff Usage = 4;
	Support Conversation = 5;
	Support Conversation B = 6;
	Support Conversation A = 7;
	Support Conversation S = 8;
	Regular Enemy Defeated = 9;
	Abnormal Enemy Defeated = 10;
	Barbarian Defeated = 11;
	Play Time = 12;
	Encounter Battles = 13;
	Advance Together = 14;
	Special Moves = 15;
	Engage = 16;
	Engage Skills = 17;
	Attack Evasion = 18;
	Chain Guard = 19;
	Chain Attack = 20;
	Chain Participants = 21;
	Break = 22;
	Smash = 23;
	Mini-game = 24;
	Ring Refinement = 25;
	Ring Synthesis = 26;
	Ring Acquisition C = 27;
	Ring Acquisition B = 28;
	Ring Acquisition A = 29;
	Ring Acquisition S = 30;
	Ring Polishing = 31;
	Phylene Investment = 32;
	Brodia Investment = 33;
	Ilusion Investment = 34;
	Solum Investment = 35;
	Investment Complete = 36;
	Investment Total = 37;
	Cooking Production = 38;
	Cooking G = 39;
	Cooking F = 40;
	Cooking E = 41;
	Cooking D = 42;
	Cooking C = 43;
	Cooking B = 44;
	Cooking A = 45;
	Cooking S = 46;
	Cooking SS = 47;
	Sleep = 48;
	Wake Up C = 49;
	Wake Up B = 50;
	Wake Up A = 51;
	Wake Up S = 52;
	Party Battle = 53;
	Party Battle Victory = 54;
	Emblem Knight Battle = 55;
	Emblem Knight Battle Victory = 56;
	Weapon Purchase = 57;
	Weapon Sword Purchase = 58;
	Weapon Spear Purchase = 59;
	Weapon Axe Purchase = 60;
	Purchase Bow = 61;
	Purchase Dagger = 62;
	Purchase Magic = 63;
	Purchase Fist = 64;
	Sell Weapons = 65;
	Purchase Items = 66;
	Sell Items = 67;
	Purchase Staff = 68;
	Purchase Accessories = 69;
	Change Outfit = 70;
	Refine = 71;
	Forging Sword = 72;
	Forging Spear = 73;
	Forging Axe = 74;
	Forging Bow = 75;
	Forging Dagger = 76;
	Forging Magic = 77;
	Forging Fist = 78;
	Engrave Crest = 79;
	Communication Battle = 80;
	Communication Battle Victory = 81;
	Relay Battle = 82;
	Relay Battle Victory = 83;
	Consecutive Battles 1 = 84;
	Consecutive Battles 2 = 85;
	Consecutive Battles 3 = 86;
	Consecutive Battles 4 = 87;
	Consecutive Battles 5 = 88;
	Consecutive Battles 6 = 89;
	P Class Change = 90;
	P Push-ups Normal = 91;
	P Push-ups Hard = 92;
	P Push-ups Expert = 93;
	P Push-ups Muscle = 94;
	P Sit-ups Normal = 95;
	P Sit-ups Hard = 96;
	P Sit-ups Expert = 97;
	P Sit-ups Muscle = 98;
	P Squats Normal = 99;
	P Squats Hard = 100;
	P Squats Expert = 101;
	P Squats Muscle = 102;
	P Dragon Shooter Normal = 103;
	P Dragon Shooter Hard = 104;
	P Dragon Shooter Expert = 105;
	P Fishing Small Fish Rod Usage = 106;
	P Fishing Sturdy Rod Usage = 107;
	P Fishing All-Purpose Rod Usage = 108;
	P Ring Polishing Heraldry Specialist = 109;
	P Consecutive Battles 1 Challenge Count = 110;
	P Consecutive Battles 2 Challenge Count = 111;
	P-Battle 3 Challenge Count = 112;
	P-Battle 4 Challenge Count = 113;
	P-Battle 5 Challenge Count = 114;
	P-Battle 6 Challenge Count = 115;
	P-Battle 1 Clear Count = 116;
	P-Battle 2 Clear Count = 117;
	P-Battle 3 Clear Count = 118;
	P-Battle 4 Clear Count = 119;
	P-Battle 5 Clear Count = 120;
	P-Battle 6 Clear Count = 121;
	P-Relay Battle 1 Start Count = 122;
	P-Relay Battle 2 Start Count = 123;
	P-Relay Battle 3 Start Count = 124;
	P-Relay Battle 4 Start Count = 125;
	P Relay Battle Starts = 127;
	P Relay Battle Carryovers = 128;
	P Casual Matches Total = 129;
	P Quick Battle Wins = 130;
	P Quick Battle Losses = 131;
	P Full Battle Total = 132;
	P Full Battle Wins = 133;
	P Full Battle Losses = 134;
	P Full Battle Defense Wins = 135;
	P Full Battle Defense Losses = 136;
	Num = 137;
}
```
</details>

# Asset Table

<details>
<summary>Modes</summary>

```csharp
public AssetTable.Modes
{
	Common = 0;
	Onmap = 1;
	Combat = 2;
	Gmap = 3;
	Num = 4;
}
```
</details>
<details>
<summary>Comment, translated via <a href="https://www.deepl.com/en/translator">DeepL.</a></summary>

```
*テストコメント* // *Test Comment*
E001、E006の闇シンクロチキの竜用 // For E001 and E006 Dark Synchro Tiki Dragon
E006の闇シンクロチキのエンゲージ技用 // For E006 Dark Synchro Tiki's Engage Skill
PID_ヴェイル_白_悪　と同じ // Same as PID_Veil_White_Evil
PID_ヴェイル_黒_悪　と同じ // Same as PID_Veil_Black_Evil
UI上で揺れ物が破綻するのでuRigを通常に戻す // Restore uRig to normal as shaking objects cause UI breakdown
c551（善）、c556（悪）、c557（フード影・善）、c559（フード影・悪） // c551 (Good), c556 (Evil), c557 (Hood Shadow・Good), c559 (Hood Shadow・Evil)
【アレンジ】アルマーズ // 【Arrangement】Almaz
【アレンジ】エリヴァーガル // 【Arrangement】Elivargal
【アレンジ】カミラの艶斧 // 【Arrangement】Camilla's Lustrous Axe
【アレンジ】サンダーストーム // 【Arrangement】Thunderstorm
【アレンジ】サンダーソード // [Arrangement] Thunder Sword
【アレンジ】トロン // [Arrangement] Tron
【アレンジ】フリズスキャルヴ/攻撃杖のため右手に // [Arrangement] Friz Scalve/For attack staff, hold in right hand
【アレンジ】ボルトアクス // [Arrangement] Bolt Axe
【アレンジ】マジックシールド // [Arrangement] Magic Shield
【アレンジ】ライトニング // [Arrangement] Lightning
【アレンジ】リザーブ // [Arrangement] Reserve
【アレンジ】ルーンソード // [Arrangement] Rune Sword
【アレンジ】レクスカリバー // [Arrangement] Lexcalibur
【アレンジ】ヴォルフバイル // [Arrangement] Wolf Bile
【アレンジ】神剣ファルシオン // [Arrangement] Divine Sword Falchion
【原作】アイムール // 【Original】Aimour
【原作】アラドヴァル // 【Original】Aradoval
【原作】アルマーズ // 【Original】Almaz
【原作】エリヴァーガル // 【Original】Elivargal
【原作】カミラの艶斧 // 【Original】Camilla's Lust Axe
【原作】キラーアクス // 【Original】Killer Axe
【原作】トロン // 【Original】Tron
【原作】フェイルノート // 【Original】Fail Note
【原作】レクスカリバー // 【Original】Lexcalibur
【原作】鉄の弓(を金色にしたもの) // 【Original】Iron Bow (golden version)
【原作】銀の槍 // 【Original】Silver Spear
【追記】原作と同じ見た目に変更 // 【Note】Changed to match original appearance
いらないかも // Might not be needed
アイビー // Ivy
アイビー / シーフ専用Infoアニメ設定用 // Ivy / Thief-exclusive Info for anime settings
アイビー / デモ以外で足音設定 // Ivy / Footstep settings for non-demo use
アイビー / デモ用の足音設定 // Ivy / Footstep settings for demo use
アクスアーマー // Axe Armor
アクセサリ屋 // Accessory Shop
アルフレッド // Alfred
アルフレッド / デモ用の足音設定 // Alfred / Footstep settings for demo use
アンナ // Anna
アンナ用 // For Anna
アンバー // Amber
アンバー / デモ用の足音設定 // Amber / Footstep settings for demo
イルの初期装備 // Il's initial equipment
イルシオン将校 // Ilusion Officer
イヴ // Eve
エルが竜石で変化した姿 // El's form transformed by dragon stone
エルが竜石で変化した姿/パペットデモ用にIKをOFF // El's form transformed by dragon stone / IK OFF for puppet demo
エルの初期装備 // El's initial equipment
エンゲージ中は胸の竜石を外す // Removes chest dragon stone during engagement
エーティエ // Aetie
オルテンシア // Ortensia
オルテンシア / デモ用の足音設定 // Ortensia / Footstep settings for demo
オルテンシア(洗脳) // Ortensia (Brainwashed)
オルテンシアE005 // Ortensia E005
オーラをまとったリベラシオン // Liberacion with aura
カゲツ // Kagetsu
カメラ/勝利画面用 // Camera/Victory Screen Use
クラン // Clan
クロエ // Chloe
クロエ / デモ用の足音設定 // Chloe / Footstep Settings for Demo
グリ // Guri
コンバット、ステータス以外では兜外す // Remove helmet outside combat and status screens
コンバット以外は盾と矢筒消す // Remove shield and quiver outside combat
ゴルドマリー // Goldmarie
ザフィーア // Zaphia
シトリニカ // Citrinica
ジェーデ // Jade
ジャン // Jean
ジャン用 // Jean Use
スタルーク // Staluk
ステータスポーズのめり込み対応 // Status Pose Sinking Adjustment
ステータスポーズめり込み対応 // Status Pose Sinking Adjustment
ステータス画面では消し去る // Remove from Status Screen
スナイパー異形兵 // Sniper Abnormal Soldier
スフォリア // Sforia
セアダス // Seadas
セピア // Sepia
セピア / デモ用の足音設定 // Sepia / Demo Footstep Settings
セリカ本人が使うのでモデル不要 // No model needed as Selica uses it herself
セリーヌ // Celine
セレスティア // Celestia
セレスティア / デモ用の足音設定 // Celestia / Demo Footstep Settings
ゼルコバ // Zelkova
ソラ // Sora
ソンブル // Sombru
ソンブル_竜型用 // Sombru_Dragon Form
ソンブル　大邪竜 // Sombru: Great Evil Dragon
チキ竜 // Chiki Dragon
ディアマンド // Diamand
デモ以外で足音設定 // Footstep settings for non-demo use
ドラゴンライド用 // For Dragon Ride
ハイアシンス // Hyacinth
ハイアシンス　異形兵だが目が赤いだけ // Hyacinth: An aberrant soldier, but only has red eyes
パネトネ // Panettone
パンドロ // Pandoro
フォガート // Fogart
フォガート / デモ用の足音設定 // Fogart / Footstep settings for demo use
フォガート(フード) // Fogart (Hood)
フラン // Fran
ブシュロン // Bouchon
ベルセルク // Berserker
ベース＋ブレス攻撃 // Base + Breath Attack
ベース＋ブレス攻撃　敵チキ // Base + Breath Attack: Enemy Chiki
ボネ // Bone
マロン // Marron
マージカノンのステータスポーズめり込み対応 // Magica Cannon Status Pose Collision Fix
ミスティラ // Mistira
メリン // Merin
メリン / デモ用の足音設定 // Merin / Demo Footstep Settings
モデル色違い // Model Color Variant
モリオン // Morion
モリオン　異形兵用の肌と目の色、鎧も白黒にする // Morion: Abnormal Soldier Skin/Eye Color, Armor Black/White
モーヴ // Mauve
モーヴ / デモ用の足音設定 // Mauve / Demo Footstep Settings
ユナカ // Yunaka
ユニット詳細ではTrailエフェクト消す // Remove Trail Effect in Unit Details
ユニークカラーセットを専用に変える // Change Unique Color Set to Dedicated
ラピス // Lapis
ラピス / シーフ専用Infoアニメ設定用 // Lapis / Thief-exclusive Info animation settings
ラファール/イルが竜石で変化した姿 // Rafale/Il's form changed by Dragonstone
ラファールが竜石で変化した姿 // Rafale's form changed by Dragonstone
ランスアーマー // Lance Armor
リュール女 // Ryuul Female
リュール女(紋章士) // Ryuul Female (Herald)
リュール女(紋章士)　DLCイベント用 // Ryuul Female (Herald) - DLC event use
リュール女(邪竜) // Ryuul Female (Evil Dragon)
リュール女　回想シーン用　姿は同じ // Ryuul Female - Flashback scene use - Appearance unchanged
リュール女　異形兵 // Ryuul Female - Abnormal Soldier
リュール男 // Ryuell Man
リュール男(紋章士) // Ryuell Man (Herald)
リュール男(紋章士)　DLCイベント用 // Ryuell Man (Herald)　DLC Event Use
リュール男(邪竜) // Ryuell Man (Evil Dragon)
リュール男　キャラ選択画面用 // Ryuell Man　Character Selection Screen Use
リュール男　回想シーン用　姿は同じ // Ryuell Man　Flashback Scene Use　Appearance Same
リュール男　異形兵 // Ryuell Man　Abnormal Soldier
リンデン // Linden
ルイ // Louis
ルイ　専用体型(顔が隠れるので) // Louis　Exclusive Body Type (Face Hidden)
ルミエル // Lumiel
ルミエル　異形兵 // Lumiel　Abnormal Soldier
ロサード // Rosard
ロサード / デモ用の足音設定 // Rosard / Footstep Settings for Demo
ヴァンドレ // Vandre
ヴァンドレ / デモ以外で足音設定 // Vandre / Footstep Settings for Non-Demo
ヴェイル // Veil
ヴェロニカ召喚味方チキ // Veronica Summoned Ally Chiki
一部のボイスは正式加入後に再生されるようにするため // Some voices are set to play after official recruitment
保険 // Insurance
兜被せる // Helmet Overlay
勝利モーションが違う // Different Victory Animation
女 // Female
尻尾攻撃 // Tail Attack
幻影飛竜は1マスサイズ // Phantom Flying Dragon is 1-tile size
敵チキ // Enemy Chiki
本モデル無し // No Base Model
武器屋 // Weapons Shop
氷のブレス // Ice Breath
炎のブレス // Flame Breath
爪攻撃 // Claw Attack
男 // Male
男　おじいさんに変更(2021/6/10) // Male Changed to Old Man (2021/6/10)
異形竜 // Abnormal Dragon
異形飛竜は2マスサイズ // Abnormal Flying Dragon is 2-tile size
白アイク // White Ike
白エイリーク // White Eirika
白エフラム // White Ephraim
白エーデルガルト // White Edelgard
白カミラ // White Camilla
白カムイ // White Kamui
白クロム // White Chrom
白クロード // White Claude
白シグルド // White Sigurd
白シグルド(馬のIK無し) // White Sigurd (no horse IK)
白セネリオ // White Senerio
白セリカ // White Selina
白チキ // White Tiki
白チキ(G001の竜化した敵チキ用) // White Tiki (for G001 dragon-form enemy Tiki)
白ディミトリ // White Dimitri
白ヘクトル // White Hector
白ベレト // White Beret
白マルス // White Marth
白ミカヤ // White Mikaya
白リン // White Lyn
白リーフ // White Leaf
白ルキナ // White Lucina
白ルフレ // White Rufus
白ロイ // White Roy
白ヴェロニカ // White Veronica
筋肉体操用 // For Muscle Training
蛮族 // Barbarians
蛮族異形兵 // Barbarian Abnormal Soldiers
表情が違うだけ // Only expressions differ
視線設定用の透明キャラ // Transparent characters for gaze settings
道具屋 // Item Shop
邪竜の章ラスボス // Final Boss of the Evil Dragon Chapter
錬成屋 // Refinery
闇のブレス // Dark Breath
闇エンゲージでアクセが外れないようにする // Prevents accessories from dropping during Dark Engage
闇エンゲージで頭アクセが外れないようにする // Prevents head accessories from dropping during Dark Engage
闇エンゲージアイビー専用(リーガル対応) // Dark Engage Ivy exclusive (Legal compliant)
闇シンクロで色々な武器を使う対策 // Countermeasure for using various weapons during Dark Synchro
霧のブレス // Mist Breath
顔アクセ装備時は蝶装備 // Equip butterfly accessory when face accessory is equipped
顔アクセ装備時は通常髪型に戻す // Reset to normal hairstyle when face accessory is equipped
黒アイク // Black Ike
黒エイリーク // Black Eirika
黒エフラム // Black Ephraim
黒エーデルガルト // Black Edelgard
黒カミラ // Black Camilla
黒カムイ // Black Kamui
黒クロム // Black Chrom
黒クロード // Black Claude
黒シグルド // Black Sigurd
黒シグルド(馬のIK無し) // Black Sigurd (No horse IK)
黒セネリオ // Black Senerio
黒セリカ // Black Selina
黒チキ // Black Tychi
黒ディミトリ // Black Dimitri
黒ヘクトル // Black Hector
黒ベレト // Black Beret
黒マルス // Black Marth
黒ミカヤ // Black Mikaya
黒リン // Black Lyn
黒リーフ // Black Leaf
黒ルキナ // Black Lucina
黒ルフレ // Black Lufre
黒ルフレ※ここは特殊対応の為、意図的にルフレにしています。 // Black Lufre ※Intentionally set to Lufre here for special handling.
黒ロイ // Black Roy
黒ヴェロニカ // Black Veronica
```
</details>

# ChapterData

<details>
<summary>Flags</summary>

```csharp
public ChapterData.Flags
{
	Sally = 1;
	CanBack = 2;
	Sight = 4;
	Kizuna = 8;
	Hub = 16;
	Gmap = 32;
	Continue = 64;
	Serious = 128;
	Casual = 256;
	Challenge = 512;
	Relay = 1024;
	Versus = 2048;
	TestMap = 4096;
	Opposition = 8192;
	HighRankItem = 16384;
	CanSlope = 32768;
	SideStory = 1073741824;
	Scenario = -2147483648;
}
```
</details>

# Chart

<details>
<summary>God Data - Flag</summary>

```csharp
public ChartGodData.Flags
{
	AddGodLueur = 1;
}
```
</details>

# Cook

<details>
<summary>Taste - Flags</summary>

```csharp
public TasteData.Flags
{
	IsBad = 1;
	DisableFoodEnhance = 2;
	IsMakeBento = 4;
}
```
</details>

<details>
<summary>Ingredients - Flags</summary>

```csharp
public FoodstuffData.Flags
{
	IsCategory = 1;
	AddToAnything = 2;
	NotAffect = 4;
	RaiseReliance = 8;
}
```
</details>

# EffectData

<details>
<summary>Types</summary>

```csharp
public EffectData.Types
{
	Once = 0;
	Endless = 1;
}
```
</details>

<details>
<summary>Residents</summary>

```csharp
public EffectData.Residents
{
	None = 0;
	Map = 1;
	Combat = 2;
	Both = 3;
}
```
</details>

# Encount

<details>
<summary>EnemyType - Flags</summary>

```csharp
public EncountJobData.Flags
{
	None = 0;
	CcRandomSelected = 1;
	Reserve = 2;
}
```
</details>

# Exercise

<details>
<summary>Exercise Types</summary>

```csharp
public Type
{
	Cancel = -1;
	PushUp = 0;
	SitUp = 1;
	Squat = 2;
}
```
</details>

<details>
<summary>Levels</summary>

```csharp
public Level
{
	Cancel = -1;
	Normal = 0;
	Hard = 1;
	Master = 2;
	Endless = 3;
}
```
</details>

# Fishing

<details>
<summary>Large Types</summary>

```csharp
public SizeRank
{
	Tiny = 0;
	Small = 1;
	Middle = 2;
	Large = 3;
	Big = 4;
	Giant = 5;
	RankCount = 6;
}
```
</details>

<details>
<summary>Shadow Sizes</summary>

```csharp
public ShadowSize
{
	Small = 0;
	Middle = 1;
	Large = 2;
	ShadowCount = 3;
}
```
</details>

# FriendListData

<details>
<summary>Levels</summary>

```csharp
public FriendListData.States
{
	Hide = 0;
	LevelNone = 1;
	LevelC = 2;
	LevelB = 3;
	LevelA = 4;
	LevelAPlus = 5;
}
```
</details>

# God

<details>
<summary>Main - Flags</summary>

```csharp
public GodData.Flags
{
	NoAddExp = 1;
	EnableRingList = 2;
	UnitIconDarkness = 4;
	GaugeDarkness = 8;
	OnlyEngageWeapon = 16;
	Armlet = 32;
	Hero = -2147483648;
}
```
</details>

<details>
<summary>Main - AI Engage Attack Types</summary>

```csharp
public GodData.AIEngageAttackTypes
{
	None = 0;
	Attack = 1;
	AttackPierce = 2;
	AttackCharge = 3;
	Heal = 4;
	Dance = 5;
	Bless = 6;
	AttackWait = 7;
	Overlap = 8;
	Summon = 9;
}
```
</details>

<details>
<summary>Level Data - Flags</summary>

```csharp
public GodGrowthData.Flags
{
	UnlockSkillInheritance = 1;
	AddEngageTurnLimit = 2;
	SubEngageCountLimit = 4;
}
```
</details>

# Hub Spawn

<details>
<summary>Phases</summary>

```csharp
public HubDisposData.PhaseType
{
	Any = 0;
	Only = 1;
	OnAndAfter = 2;
}
```
</details>

<details>
<summary>Timezone Flags</summary>

```csharp
public HubDisposData.TimezoneFlags
{
	Morning = 1;
	Day = 2;
	Evening = 4;
	Night = 8;
}
```
</details>

<details>
<summary>Content Types</summary>

```csharp
public HubDisposData.Type
{
	Move = 0;
	Event = 1;
	PriorityCharacter = 2;
	RandomCharacter = 3;
	God = 4;
	NormalCharacter = 5;
	Item = 6;
	Animal = 7;
	Material = 8;
	AnimalItem = 9;
	Num = 10;
}
```
</details>

<details>
<summary>Access Types</summary>

```csharp
public HubDisposData.AccessTypes
{
	None = 0;
	Menu = 1;
	Door = 2;
}
```
</details>

<details>
<summary>Idle Types</summary>

```csharp
public HubDisposData.IdleTypes
{
	Default = 0;
	OnlyNeckAim = 1;
	NoTurn = 2;
}
```
</details>

<details>
<summary>Dispos Types</summary>

```csharp
public HubDisposData.DisposTypes
{
	NoneIK = 0;
	UseIK = 1;
	Swiming = 2;
}
```
</details>

# MascotAccData

<details>
<summary>Types</summary>

```csharp
public MascotAccData.PartsType
{
	Head = 0;
	Tail = 1;
	Num = 2;
}
```
</details>

# Profile

<details>
<summary>Conditions</summary>

```csharp
public ProfileCardCondition
{
	Uncondition = 0;
	CompletedChapter = 1;
	CompletedGame = 2;
	UnitJoined = 3;
	GodJoined = 4;
	Achievement = 5;
	ClassChangeFirstAccess = 6;
	Sortie5TimesWithAllUnit = 7;
	RelianceC_All = 8;
	RelianceA = 9;
	RelianceS = 10;
	GodLevel10 = 11;
	GodLevelMax = 12;
	AnimalFirstCapture = 13;
	HubFacilityFirstAccess = 14;
	MascotJoined = 15;
	MascotPointMax = 16;
	E004_WinningCountSatisfied = 17;
}
```
</details>

<details>
<summary>Categorys</summary>

```csharp
public ProfileCardVisualMenu.Category
{
	Bg = 0;
	Frame = 1;
	TextDeco = 2;
	TextColor = 3;
	CharacterStamp = 4;
	Num = 5;
}
```
</details>

# RelianceData

<details>
<summary>Levels</summary>

```csharp
public RelianceData.Level
{
	None = 0;
	C = 1;
	B = 2;
	A = 3;
	APlus = 4;
	Num = 5;
}
```
</details>

# Ring

<details>
<summary>Bond Rings - Ranks</summary>

```csharp
public RingData.Ranks
{
	C = 0;
	B = 1;
	A = 2;
	S = 3;
	Max = 4;
}
```
</details>

<details>
<summary>Polish Voice - Labels</summary>

```csharp
public RingCleaningVoiceData.VoiceLabel
{
	Touch01 = 0;
	Touch02 = 1;
	Touch03 = 2;
	Touch04 = 3;
	Touch05 = 4;
	Touch06 = 5;
	Touch07 = 6;
	Touch08 = 7;
	Touch09 = 8;
	Touch10 = 9;
	Dirt01 = 10;
	Dirt02 = 11;
	Dirt03 = 12;
	Thank01 = 13;
	Thank02 = 14;
	Thank03 = 15;
}
```
</details>

<details>
<summary>Polish Voice - Play Situations</summary>

```csharp
public RingCleaningVoiceData.Situation
{
	Start = 0;
	CleanStronglyNotDirty = 1;
	CleanDirty = 2;
	CleanStronglyDiry = 3;
	Finish = 4;
}
```
</details>

# Shop

<details>
<summary>Attributes</summary>

```csharp
public ShopDataBase.AttributeType<T>
{
	None = 0;
	RandomGift = 1;
}
```
</details>

# TerrainData

<details>
<summary>Layers</summary>

```csharp
public TerrainData.Layers
{
	Lower = 0;
	Upper = 1;
}
```
</details>

<details>
<summary>Prohibitions</summary>

```csharp
public TerrainData.Prohibitions
{
	None = 0;
	All = 1;
	Ground = 2;
	Near = 3;
}
```
</details>

<details>
<summary>Destroyers</summary>

```csharp
public TerrainData.Destroyers
{
	None = 0;
	Player = 1;
	Enemy = 2;
}
```
</details>

<details>
<summary>Commands</summary>

```csharp
public TerrainData.Commands
{
	None = 0;
	TorchOn = 1;
	TorchOff = 2;
}
```
</details>

<details>
<summary>Flags</summary>

```csharp
public TerrainData.Flags
{
    Door = 1,
    Treasure = 2,
    Visit = 4,
    BowCannon = 8,
    MagicCannon = 16,
    FireCannon = 32,
    NoShadow = 128,
    FootSmoke = 256,
    FootPrint = 512,
    Roof = 1024,
    SightMasking = 2048,
    NotStun = 4096,
    NotEngageAdd = 8192,
    FlyEnable = 16384,
    EngageHeal = 32768,
    NotTarget = 65536,
    NotWarp = 131072,
    DamageHalfDisplay = 262144,
    HideBreakIcon = 524288,
    ShowPhaseIcon = 1048576,
    Immobile = 536870912,
    Minimap = 1073741824,
    HelpSpot = -2147483648,
}
```
</details>

# TutorialData

<details>
<summary>Types</summary>

```csharp
public TutorialData.Types
{
	Battle = 0;
	God = 1;
	Hub = 2;
	KizunaGmap = 3;
	Challenge = 4;
	PickUp = 5;
	None = 6;
	Num = 7;
}
```
</details>

<details>
<summary>Notices</summary>

```csharp
public TutorialData.Notices
{
	Normal = 0;
	Silent = 1;
	Forced = 2;
}
```
</details>

<details>
<summary>SS Types</summary>

```csharp
public TutorialData.SSTypes
{
	Common = 0;
	ByLanguage = 1;
}
```
</details>

# WyvernRide

<details>
<summary>Target 1-8</summary>

```csharp
public FadeType
{
	Zero = 0;
	VeryFast = 1;
	Fast = 2;
	Normal = 3;
	Slow = 4;
	VerySlow = 5;
}
```
</details>

# Misc.

<details>

# Credits

<details>
<summary>Types</summary>

```csharp
public EndRollData.Kind
{
	None = 0;
	Staff = 1;
	Name1 = 2;
	Name2 = 3;
	Name3 = 4;
	Cast = 5;
	CompanyS = 6;
	CompanyM = 7;
	CompanyL = 8;
	Image = 9;
	SpaceS = 10;
	SpaceM = 11;
	SpaceL = 12;
}
```
</details>

# KeyHelp

<details>
<summary>Button Index</summary>

```csharp
public KeyHelpController.Type/KeyHelpTitleBarController.Type
{
	A = 0;
	B = 1;
	X = 2;
	Y = 3;
	L = 4;
	R = 5;
	LR = 6;
	ZL = 7;
	ZR = 8;
	ZLR = 9;
	Plus = 10;
	Minus = 11;
	Up = 12;
	Down = 13;
	UpDown = 14;
	Left = 15;
	Right = 16;
	LeftRight = 17;
	StickL = 18;
	StickR = 19;
	Num = 20;
}
```
</details>

# RangeData

<details>
<summary>Value 1-8</summary>

```csharp
public RangeData.Targets
{
	None = 0;
	Self = 1;
	Enemy = 2;
	Friend = 3;
	Both = 4;
}
```
</details>

</details>

</details>