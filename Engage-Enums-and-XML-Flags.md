This page covers flags and enums used in Engage's XML data files. 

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
<summary><code>PersonData.Attrs/SkillData.Efficacy</code> - The effectiveness flags. <code>SkillData.EfficacyValue</code> is the effectiveness weapon might multiplier.</summary>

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

# PersonData

<details>
<summary>Flags</summary>

```csharp 
public PersonData.Flags
{
	CandidateForFiend = 1,		// Supportable? idk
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
public enum PersonData.ExistDieTiming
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
<summary>Country</summary>

```csharp
public enum PersonData.Country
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
<summary>Colors</summary>

```csharp
public enum PersonData.Colors
{
	None = 0,
	Red = 1,
	Green = 2,
	Blue = 3,
}
```
</details>

# JobData

<details>
<summary>Rank</summary>

```csharp
public JobData.Rank
{
	Low = 0,		// Base Class if JobData.MaxLevel is 20, Special Class if JobData.MaxLevel is greater than 20
	High = 1,		// Promoted or Advanced Class
}
```
</details>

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
<summary><code>JobData.MoveType</code> determines the general terrain cost of the class.</summary>

```csharp
public enum JobData.MoveTypes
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

# ItemData

<details>
<summary>Kinds</summary>

```csharp
public enum ItemData.Kinds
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
<summary>UseTypes</summary>

```csharp 
public enum ItemData.UseTypes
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
public enum WeaponAttrs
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
<summary>Flags</summary>

```csharp 
public enum ItemData.Flags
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

These flags may not exist as a data type. Probably done in code, & only the attacking weapon is referenced. Checks if unit can break foe in phase they can initiate.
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

# Terrain Data

<details>
<summary>Flags</summary>

```csharp
public enum TerrainData.Flags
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