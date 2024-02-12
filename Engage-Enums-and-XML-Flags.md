This page covers flags and enums used in Engage's XML data files. 

`Enums` are a set of named values, that each of values represented by number (starting from 0). They represent a unique state and cannot be combined. 

`Flags` are several true/false values that are represented by a single number. Each flag is a power of 2 that marks a condition/state to be `true`. You can combine multiple flags by adding the values together if multiple conditions are true.

> For example: Rosado's starting weapon proficiencies of `Lance` and `Axe` would be `12` (`4` + `8`) for his Person entry for the `Aptitude` field. This will mark Rosado having both innate `Lance` and `Axe` proficiencies as a result.

> [!TIP]
> Since each flag is a power of 2, you can quickly add all preceding flags by doubling the last value and subtracting one.
> If wanted to have someone with all weapon proficiencies, the resulting flag would be `1023` (multiplying 512 by 2 and subtracting 1).

# Common Flags/Enums
`WeaponMask` - used for weapon proficiencies in `Person` and weapon restrictions in `Skill`. 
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

`Person.Attrs`/`Skill.Efficacy` - The effectiveness flags. `SkillData.EfficacyValue` is the effectiveness multiplier.

```csharp
public PersonData.Attrs
{
	 None = 0, 
	 Walk = 1, 	 	 // Infantry
	 Horse = 2, 	 	 
	 Heavy = 4, 	 	 // Armored
	 Fly = 8, 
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

# PersonData Flags/Enums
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
public PersonData.Timing
{
	None = 0,
	Begin = 1,			// Character can die at the start of the chapter
	End = 2,			// Character can die at the end of the chapter
	Chapter = 3,			// Unused - During the chapter?
	Eternal = 4,			
}
```