This page covers flags and enums used in Engage's XML data files. 

`Enums` are a set of named values, that each of values represented by number (starting from 0). They represent a unique state and cannot be combined. 

`Flags` are several true/false values that are represented by a single number. Each flag is a power of 2 that marks a condition/state to be `true`. You can combine multiple flags by adding the values together if multiple conditions are true.

> For example: Rosado's starting weapon proficiencies of `Lance` and `Axe` would be `12` (`4` + `8`) for his Person entry for the `Aptitude` field. This will mark Rosado having both innate `Lance` and `Axe` proficiencies as a result.

> [!TIP]
> Since each flag is a power of 2, you can quickly add all preceding flags by doubling the last value and subtracting one.
> If wanted to have someone with all weapon proficiencies, the resulting flag would be `1023` (multiplying 512 by 2 and subtracting 1).

# Common Flags/Enums
`WeaponMask` - used for weapon proficiencies (`Aptitude` and `SubAptiude`) in `PersonData` and weapon restrictions (`WeaponProhibit`) in `SkillData`. 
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

`PersonData.Attrs`/`SkillData.Efficacy` - The effectiveness flags. `SkillData.EfficacyValue` is the effectiveness weapon might multiplier.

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

# PersonData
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
`PersonData.ExistDieTiming` controls when the character can die (defeated with a death quote). Paired with `PersonData.ExistDieCid` to specify the earliest chapter the character can die.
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
```csharp
public enum PersonData.Colors
{
	None = 0,
	Red = 1,
	Green = 2,
	Blue = 3,
}
```
# JobData
```csharp
public JobData.Rank
{
	Low = 0,		// Base Class if JobData.MaxLevel is 20, Special Class if JobData.MaxLevel is greater than 20
	High = 1,		// Promoted or Advanced Class
}
```
```csharp
public JobData.Flags
{
	CanCC = 1,		// Allows unit to class change to this class. Must be the unit's default class in PersonData
	AnyoneCC = 2,		// Any unit can class change into this class.
	FemaleOnly = 4,		// Female gender-locked class
	EncountMap = 8,		// Class can be used in skrimishes
}
```
`JobData.MoveType` determines the general terrain cost of the class.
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
# ItemData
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

###### Interaction Data Flags
These flags may not exist as a data type, but do as a value used in Item.xml `Flag`s. Probably done in code, & only the attacking weapon is referenced. Checks if unit can break foe in phase they can initiate.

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