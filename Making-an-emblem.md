> [!NOTE]
> Info in any Lythos or [Cobalt Wiki](https://github.com/Raytwo/Cobalt/wiki) page may be unneccessary, disorganized, outdated, inaccurate, missing, etc, so we highly encourage you to edit pages to improve them!
> 
> Assume everything is straight from the game unless stated otherwise & if there are any restrictions, you can [code mod](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) your way out of them. 
>
> This guide explains how to make an emblem using [Astra,](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra) [Unity](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) & Lua scripts.
>
> There is some gamedata you may not be able to edit with Astra. You can use this [linked tool](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools#assetstudiogui) to extract files. Or you could edit the XML files after making an edit in Astra & saving, then use a text editor like [Notepad++](https://notepad-plus-plus.org/) in both cases.
>
> While testing your Astra/XML/TXT edits & your game is running, please use the [Cobalt reload gamedata feature!](https://github.com/Raytwo/Cobalt/wiki/Game-data-&-message-reload) It's a huge time save!

[Lip sync,](https://github.com/DivineDragonFanClub/Lythos/wiki/Fixing-Lip-Sync-Animations-for-uHeads) [sound banks,](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Voice-SoundBank)  [& Bond conversations](https://github.com/DivineDragonFanClub/Lythos/wiki/Puppet-Files-(Cutscenes)) weren't covered.

May be covered at a later date.

Cobalt can read up to 128 unique emblem entries!

## God
<details>

Click `God` in the navbar, then click `...` at the top left.

![God](https://github.com/user-attachments/assets/fb2a8c46-e7bd-4908-bbff-796928c6fa8f)

> **Important**<br>
> You'll need to add two items right away, due to a scrolling [bug as of writing.](https://github.com/thane98/Astra/issues/23)

First item is going to be the emblem equip. Give it a unique ID, name of emblem is best.

If you named your emblem:
<img src="https://github.com/user-attachments/assets/dfeeac6e-def7-407e-b42e-ef241732a0e1" />

> **Important**<br>
> The name of the second item must start with `相手` & then immediately match the ID of the first item. This version of the emblem needs to be assigned the `Enemy` force in its `ForceType`.

The enemy version should be named:
<img src="https://github.com/user-attachments/assets/a742bbef-3d2b-4f6f-b40d-bb1959070ca7" />

Now to explain the fields.
</details>

###### Fields
<details>

**MID** - Top bar is name address, bottom bar is name itself. All MID addresses are named as `MGID_NameOfEmblem` so do the same. If you named your emblem `Ephraim`, naming it `MGID_Ephraim` is a good choice.

**NickName** determines the background colour when unit with emblem does their Engage Attack animation. If you didn't make one, you can reuse one.<br>
Named as `MGID_H_NameOfEmblem_Nickname`, example, `MGID_H_Marth_Nickname`.<br>
[Video of all Engage Attack animations.](https://youtu.be/u87VXsT_axM)

**ASCII Name** - <u>Case sensitive!</u> Many but not all sprite files, such as rings, portraits, & engrave copy the **ASCII Name** so that it shows up in game. This is used when you make your [emblem ring](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem/#emblem-ring) & [emblem bond LEVEL UP! image.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem/#bond-level-up-image) If you're adding custom engrave sprites, you should read the [Godsymbol row here](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) & you should include a txt file with it. The sprite must be fully white, and the text file will only contain one hex number which colors the sprite ingame. The color inside the text file is written as `#XXXXXX`, replace X with lowercase letters & digits.

You can search for a hex color picker online if you don't like this [one.](https://search.brave.com/search?q=hex+color)

**Asset ID** is used in the Asset Table for the game to pick which Engage Attack animation to use. More on that later.

**Face Icon Name** are for blue & "good" versions of emblems. Corrupted are the same thing except red & "evil" versions of emblems. New face icons are added as [Mapstatus (Godface)s.](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites)

<br>

For both Ring fields, top field is the name address, bottom field is the actual text ingame, both are needed for text to show ingame. Both flavor text that show in the Ring Reference menu, but much of the text in that menu is [uneditable in Astra as of writing.](https://github.com/thane98/Astra/issues/72) You'll have to add it an [old fashioned way.](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) The [Godface sprite](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) also is shown in this menu, it's name should match the `Astra - God - Main - ASCII Name` you gave your emblem.

**Ring Name** - Top field named as `MGID_Ring_NameOfEmblem`. In vanilla, written as `Ring of the...`, but you don't have to name yours like that.

**Ring Help** - Top field named as `MGID_H_Ring_NameOfEmblem`, bottom field is the actual text ingame. The text here for vanilla emblems is formatted like
<br>The ring where NameOfEmblem sleeps.
<br>A something special about the Emblem's character.

<br>

**Unit Icon**

Sprite of unit. This is used as part of the name in job custom sprites. For icons that show up during Engage, they are named as such, `CharacterIconIDE_GodUnitIcon_EquippedWeapon`. Make sure your icon names are unique.

If El's character icon is `099El`<br>your engaged `E_`<br>the emblem icon equipped is `536Ephraim`<br>but you don't have a weapon equipped `_NoWeapon`, it should be named<br>`099ElE_536Ephraim_NoWeapon`.

You only need to make a `_NoWeapon` icon if you want a unique icon to constantly show, you can make more if you want weapons to show for icons when they are equipped.

![EngageIcon](https://github.com/user-attachments/assets/694a5a4c-a9d4-4774-bd93-ebd65b486700)

There's a table in [Custom sprites](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) that will help you find the proper name for your sprites.

<br>

**Changed**

Set when you want to have multiple people within an emblem & you want to be able to swap the main emblem character. For every emblem that can swap characters, they must have their own unique set of GIDs. If you're making a copy of the Eirika emblem, you need to create two `GID`s.

This is set for Eirika, for the Night and Day mechanic & for Edelgard. If there is two, you use a skill like Night & Day to switch between characters. If there's at least 3 `PID`s in Changed, at the start of each turn, the Emblem by your side will be randomly set as one of the `PID`s.<br>

The skills related to Night & Day:

![NightandDay](https://github.com/user-attachments/assets/41f7d5c5-874a-40ed-b89e-e7dc100eed7b)

<br>

**Link**

Set for Emblem Alear, with Alear's PID written in the field. Enables person written in PID to be able to Engage+ with allies, when you obtain the emblem that allows them to do so.

If you'd like to have your Engage+ emblem show up in your emblem list without being able to equip that emblem, you need to give your [emblem the Hero Flag.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#god) Emblem Alear doesn't need it as it gets added on when the data is proccessed, but your other Engage+ emblems will.

[As of writing, you can't add the Hero flag with Astra.](https://github.com/thane98/Astra/issues/33)

Can't inherit skills with Engage+ emblems & units can only increase in bond level through support levels with the unit that can initiate the Engage+.

* None: Bond Level 1
* C: Bond Level 5
* B: Bond Level 10
* A: Bond Level 20
* Pact Ring: Bond Level 21

You can only have one Pact Ring support for each save file. Whoever is the highest in the `Characters` list & has [`SID_主人公`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) in their `Common Skills` is the sole person that can give the Pact Ring.

> **Warning**<br>
> A PID can't be used as the Link for more than one emblem, otherwise your ring inventory will be empty.

<br>

**Engage Haunt** is only set for Chrom emblems and it refers to Robin's `PID`. Makes character written here show during chain attacks.

**Level** is the Bond Level the emblem joins as for everyone. All pre-existing emblems are set to 1, but you don't have to do that.

<br>

**ForceType**

| Value | Description |
|-|-|
| 0 | Emblem you can equip. |
| 1 | Emblem you can fight against in maps & the arena. |

<br>

If your Emblem is a **Female**, have Female be 1, otherwise leave it as 0.

<br>

**Good Weapon**

Checked for when the `紋章士の得意武器` [skill command](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) is used. This is used in [Weapon Sync[+].](https://fireemblemwiki.org/wiki/Weapon_Sync)

Each emblem is assigned a Good Weapon value, here's what they mean & who has what in vanilla:

| Value | Weapon | Emblem |
|-|-|-|
| 0 | None | Robin |
| 1 | Sword | Marth, Sigurd, Roy, Leif, Lucina, Ike, Byleth, Corrin, Eirika, Alear, Chrom |
| 2 | Lance | Ephraim, Dimitri |
| 3 | Axe | Edelgard, Hector, Camilla |
| 4 | Bow | Lyn, Claude |
| 5 | Dagger | No one. |
| 6 | Tome | Celica, Micaiah, Veronica, Soren |
| 7 | Staves | No one. |
| 8 | Arts | No one. |
| 9 | Special | Tiki |

<br>

**Sort** determines where the emblem is placed in the list of your emblem inventory. The higher the number, the lower you are on that list.

**Engage Count** [refers](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210388/) to the Engage Meter, the light blue things that you get from using staves on allies & attacking. All emblems are set to 7. Its best to set it as 7, to ensure the UI is always accurate.

**Engage Attack** - This field will automatically make whatever skill is set in here a command, no matter it's [Timing.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#Timing) Can only use once per Engage. 

This is the only way that allows Skill.xml field Rewarp to work. Rewarp is set to at least one for all [Warp Ragnarok](https://fireemblemwiki.org/wiki/Warp_Ragnarok) skills. Rewarp range's is calculated by <br>[Unit's Starting Position from before you moved] + [Rewarp Value] + [Unit's Movement]<br>Therefore moving before selecting a Rewarp Engage Attack is pointless.

<br>

**Engage Attack Rampage**

Replaces the Engage Attack when unit is Rampage mode. When unit is in Rampage mode, their Bond Level with the emblem can only increase to 2. All this means in vanilla is that unit gains another weapon, but you can do more than that, whatever Bond Level permits.

Units enter Rampage mode through `Chapter` [`Dispos`](https://github.com/DivineDragonFanClub/Lythos/wiki/Dispos-Enemy-AI#dispos-flags-enums) files. Every unit on map starts in `State0`, which is likely always 0 in vanilla, but can be 1.

After an HP bar is depleted, they enter the next State, `State1`. After another HP bar is depleted, unit reaches `State2`, etc... If the value is 1, the unit goes into Rampage. -1 means they keep the previous state the unit is in. The unit can go back & forth to normal mode, to Bond Level 1, if the next State is 0, then 1 to go to Rampage mode, etc... 

In this gif, in M014.xml, `State0` is 1, & `State2` is 0. Lance/Axe/Tome breaker were added to Bond Level 2's `Synchro Skills`. `GID_M014_敵ベレト`'s Engage Attack Rampage was set to Lodestar Rush. You can use the Time Crystal to turn off the Rampage smoke when unit goes from Rampage mode to normal.

![Rampage](https://github.com/user-attachments/assets/0b6dc8d7-5360-4f18-a1d8-5f809f733f68)

This is empty for every emblem in vanilla. Ally Team can go into Rampage but can't access Engage skills in general. Player Team can't Rampage.

> **Important**<br>
> When recruiting a unit with an emblem that is affected by Rampage, the latest time you should remove the emblem is the end of the chapter. Keeping this type of emblem will freeze the game if you hover over it via unit when its equipped/emblem ring inventory list, etc...

<br>

**Engage Attack Link**

Overrides Engage Attack to a version that shows when adjacent to the **Link Emblem** if there is one set, like all DLC emblems except Veronica. If **Link Emblem** not set & Emblem can Engage+ like for Emblem Alear, Engage Attack is overrided when Engage+ link partners are adjacent.

> **Note**<br>
> When emblem can Engage+, has Link Emblem set & Engage+ partners are beside each other when Engage Attack is used, the "Link! Alear & Another Emblem's Bond" will appear even if the unit with the Link Emblem isn't adjacent.

[Link](https://youtu.be/uUpwLcbrAVc) to Emblem Alear Engage Attack Link video.<br>[Link](https://www.youtube.com/@BuffMaister/search?query=Fire%20Emblem%20Engage%20Link) to videos of all the Engage Attack Link effects & animations in vanilla.

Interacts weirdly with Skill.xml field Rewarp.<br>Notice how there's no Engage Attack Link pop up in the first attack & that it uses [Override's](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#target) lightning map animation.<br>In the second, the [IconLabel](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#iconlabel) changes from [Override's](https://fireemblemwiki.org/wiki/Override) to [Warp Ragnaroks.](https://fireemblemwiki.org/wiki/Warp_Ragnarok)<br>Everything else abnormal is from mods.

https://github.com/user-attachments/assets/716d4aa2-5c83-4474-9118-196f23fd8747

<br>

**GBID GodBond ID**

Every emblem must have a unique **GBID** - The game use this to manage bond levels and everything regarding sync skills/inheritable skills. If a GBID is not unique then bonds/skills will be shared with all emblems with the same GBID.

It's named as `GBID_NameOfEmblem`. If your emblem is named Ephraim, naming it `GBID_Ephraim` is a good choice..

Emblems that live in the same ring should share the same **GBID** though. Eirika & Ephraim share one, Chrom & Robin share one, & so do Edelgard, Dimitri & Claude.
 
<br>

**Grow Table** is set as `GGID_NameOfEmblem`. If you named your emblem `Ephraim, naming this field `GGID_Ephraim` is a good choice. It's basically an emblem's Level Data. More on Level Data later.

**Level Cap** is the Bond Level cap for units. Base Emblems are set to 11. DLC Emblems are set to 99. The actual cap in game is **Level Cap** -1.

<br>

**Unlock Level Cap Var Name**

All base emblems have this.

Their named as `G_JapaneseNameOfEmblem`+ `レベルキャップ解放`<br>
Lucina's is `G_ルキナ` + `レベルキャップ解放`, altogether `G_ルキナレベルキャップ解放`<br>
Lyn's is `G_リン` + `レベルキャップ解放`, altogether `G_リンレベルキャップ解放`

This variable allows the `紋章士外伝_レベルキャップ開放( godName, message )` script function to work.<br>
It releases the Emblem Level Cap.  This is used in Emblem Paralogues scripts to unlock further bond levels.<br>
In Lucina's paralogue it's written as `紋章士外伝_レベルキャップ開放( "ルキナ", "S003" )`<br>[Link.](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.puih27kj3s07)

M stands for Main, M000-M026 are internal names for Chapters 0-26.<br>
S stands for Side, S001-S015 are internal names for Paralogues 1-15.<br>
G stands for God, God is the internal name for Emblems, G001-G006 are internal names for Divine Paralogues 1-6.<br>
E stands for Evil, the internal name for Fell Xenologue, E001-E006 are internal names for Fell Xenologues 1-6.

[Link](https://fireemblemwiki.org/wiki/List_of_chapters_in_Fire_Emblem_Engage) to list of all chapters. 

<br>

**Synchro Bonuses** are usually set in chapter specific versions that buffs specific stats, but can be negative. Vanilla emblems you can equip have all of them set to 0, but you can have it different.

<br>

**Flags**

**No Added Exp** checked disables unit from gaining bond level experience with emblem.

**Enable Ring List** checked will allow you to make rings with the emblem, if there is at least one ring in the emblems list.

**Unit Icon Darkness & Gauge Darkness**

checked will have the emblem use the red "evil" version of the unit icon & engage meter instead. Equippable emblems use regular unit icons & gauges. You should use regular gauges since only regular gauges have the pictures necessary to keep track of the engage meter.

| Unit Icon | Unit Icon Darkness |
|:-:|:-:|
| <img alt="Face_Marth" src="https://github.com/user-attachments/assets/bda692cb-9587-4d6f-939a-1678ce9be9b0" /> | <img alt="Face_MarthDarkness" src="https://github.com/user-attachments/assets/12955c1b-7fbd-4ba6-9565-71e97c1e8077" /> |

| Gauge | Gauge Darkness |
|:-:|:-:|
| <img alt="EngageGauge7_1" src="https://github.com/user-attachments/assets/76e39656-3868-4d92-ab83-27126a141505" /> <img alt="EngageGauge7_7_1" src="https://github.com/user-attachments/assets/85965374-2d1d-45e3-8a01-230a00431437" /> <img alt="EngageCount4_1" src="https://github.com/user-attachments/assets/d9cbc80c-55ae-4753-8ed1-f6d63ffad062" /> | <img alt="DarknessSynchro" src="https://github.com/user-attachments/assets/4fb3c069-01c1-4021-9cdf-e44119ec0c53" /> <img alt="CountMaxEffectRed" src="https://github.com/user-attachments/assets/0cba5db1-f31e-41e1-befc-aa8070a5a3b5" /> <img alt="DarknessRampage" src="https://github.com/user-attachments/assets/cf42426e-3179-44d8-bd90-6ec674dd3b5d" /> |

Only **Engage Weapons** is checked for Tiki. When checked, unit is only allowed to attack with engage weapons when engaged.

**Armlet**

Checked for DLC Emblems. Removing it will affect DLC emblems. While removed, emblem thumbnails use their bond ring version instead if they have it. Veronica uses the Lythos symbol for her thumbnail. It will also make their bracelets invisible, & choosing to polish them will blackout the screen, softlocking the game.

> **Important**<br>
> If your emblem is within a bracelet, you should check this off to avoid these issues.

<br>

**AI Engage Attack Type**

Allows AI units equipped with emblems in Nintendo Switch online modes to use the correct engage attack, or enemies with ``AI_AT_Versus`` AI. Match the value with whatever engage attack most resembles the one for your custom emblem.

| Value | Term | Emblem |
|-|-|-|
| 0 | None | Ephraim, Alear, Robin, all the chapter specific versions of emblems. |
| 1 | Attack | Marth, Celica, Roy, Leif, Lucina, Lyn, Corrin, Eirika, Edelgard, Dimitri, Claude, Soren, Chrom  |
| 2 | AttackPierce | Sigurd |
| 3 | AttackCharge | Ike |
| 4 | Heal | Micaiah |
| 5 | Dance | Byleth |
| 6 | Bless | Tiki |
| 7 | AttackWait | Hector |
| 8 | Overlap | Camilla |
| 9 | Summon | Veronica |

<br>

Now that you're finished, duplicate the item to create an enemy version, by using ``GID_相手`` prefix for the GID. Make sure that this version of the emblem has a different GBID (GBID_相手xxxx is fine) and is ForceType=Enemy.

| Equip | Enemy |
|-|-|
| ![EquipDiff](https://github.com/user-attachments/assets/a920bc07-7f33-4f58-9f0d-72c29ef6edc7) | ![ArenaDiff](https://github.com/user-attachments/assets/0036dde9-dbe8-4e14-a65e-47fb9e837bc0) |
</details>

### Level Data
<details>

This section is for the telling the game which items, skills & proficiencies units gain during specific bond levels.

Click Level Data, then scroll down to the bottom of the list. After, right click the grey box with dots inside, beside the Chrom text, then click Duplicate. Chrom's grey box is chosen simply for convenience.

![Level Data](https://github.com/user-attachments/assets/2076d7a0-acfd-45f2-b416-8e6bd975eb63)

Have the ID be the same as the GID in Main.

Click the arrow beside the new item. Then click Level 1.

If you're not reusing skills or items, you can clear them by clicking X for each skill & item. To remove slots completely, click the - button.

![Level Data 2](https://github.com/user-attachments/assets/be07a374-bbd6-446e-82fb-1d3874b0fab5)

Stat bonus skills like Speed + 1 are always set in **Synchro Skills** to be emblem equip bonuses but you can put them anywhere.<br>
`SID_敵エンゲージ技ダメージ軽減` is set for every emblem's **Engage Skills** in Level 1, it reduces Foe Engage Attack Damage by 20%. You can change it to a different one.

**Engage(Infantry)** are for units engaged in the Back Up class type, **Engage(Fist)** are for units engaged in the Qi Adept class type.

Clicking **Engage(Class Type**) field bars
<br>is not supposed to drop down skills
<br>it's supposed to drop down items.
<br>[Issue has already been made.](https://github.com/thane98/Astra/issues/45)

**Aptitude** is proficiencies gained during that level. You can learn multiple proficiencies in a level. Click [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) to see which numbers grant which proficiency.

> **Important**<br>
> Do not have Aptitude above 0 for the Level you set in Main. Having the emblem give proficiencies in the same Bond Level the Emblem joins as will cause the game to freeze when you equip that emblem.

**Aptitude Cost Weapon** is usually set to 100 when a specific proficiency is gained, but unknown what it actually does. If gaining Sword proficiency, set Aptitude Cost Sword to 100 to be safe, etc...

**Flags**<br>
1 - Enables Inheritance for unit. Doesn't work if set before Level 5. Flag set in Level 5 in vanilla.<br>
2 - Reduces number of engage meter charges needed to Engage by 1. Flag set in Level 11 in vanilla.<br>
4 - Allows for unit to stay engaged for 1 more turn. Flag set in Level 20 in vanilla.

Usually emblems follow a pattern of Level 1, 10, & 15 each granting a new Engage Weapon units can used when they reach those Bond Levels. You don't have to follow this pattern.

Once you are done with Level Data, use Insert Below to put it at the bottom.
</details>

## [Items](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item)
<details>

Add another item like you did before.

![Items](https://github.com/user-attachments/assets/9001b20f-e188-475b-a92d-fb6f3b2425c2)

This is what an engage item typically looks like. There is more data you can edit if you scroll down.

![Engage Item](https://github.com/user-attachments/assets/30b09483-ba59-4895-acd8-f6c35b2f5ab7)

Make sure the `Rare`, `Cannot Trade` & `Engage` are checked. `Rare` means you can't discard or sell the weapon.

For every item your emblem can grant during Engage, you must create another copy of it, and have it look like this.

![Solo Item](https://github.com/user-attachments/assets/20f444e6-ce53-4692-9a1d-3d11d61d7361)

Make sure you uncheck `Engage`.

> **Important**<br>
> The solo weapon is used for the Arena. If it does not exist & it's ID doesn't end in `_通常`, the game will softlock if you choose to fight the emblem in the arena.

You also use this weapon if you want to fight the emblem in a paralogue or if you want the emblem to summon with the weapon.

> **Important**<br>
> An emblem can't give more than 3 Engage items at a time. If an Emblem gives more than 3 Engage items at a time, the game will freeze if you equip that emblem.

[Can't edit augment engage weapon data with Astra as of writing.](https://github.com/thane98/Astra/issues/62)

Once you're done making your items, you can put them the God Level Data section.

</details>

## [Characters](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character)
<details>

![Characters](https://github.com/user-attachments/assets/b93f99c5-7c73-423b-89b2-13041abd6a65)

You'll need at least 1 version of your emblem, for the Arena. You can make two more, if you want to be able to fight the emblem like in a paralogue, & if you want to be able to summon it.

If you want, you can have an icon specifically for your emblem. Characters icon are named as:

| Male | Female |
|-|-|
| `CharacterIconID_ClassUnitIcon(M)_EquippedWeapon`<br> ![Male Alear](https://github.com/user-attachments/assets/5235c3b9-e997-40d2-992f-b95e882720d5) | `CharacterIconID_ClassUnitIcon(F)_EquippedWeapon`<br> ![feMale Alear](https://github.com/user-attachments/assets/2eb69eda-4a77-439c-822c-1d6748d4aa09) |

Rosado uses female icons/bodies/animations because he has the [Crossdress Flag enabled in Characters.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#core)

The ClassIconWeapon field is usually set as `NoWeapon`, but can set to a different default icon if desired.

Your emblem will usually be in a unique class, so their icon will be named something like:<br>`536Ephraim_536Ephraim_NoWeapon`.

[To make a new class for your emblem...](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class)

</details>

###### Arena
<details>

When you're adding an item, make sure it starts with `PID_闘技場_` + `GID of your emblem`.<br>
If you're emblem GID is `Ephraim`, it would be: `PID_闘技場_Ephraim`.

Remember to give Arena version the item the Emblem gives last.

For example, if the last Engage item Marth gives is Falchion Engage version, in Characters, they should have the solo version of Falchion in their `Items`.

![Arena Character Weapon](https://github.com/user-attachments/assets/b5430e6d-3d50-4265-a3a8-c0dc5fbc15a8)

![Arena Character](https://github.com/user-attachments/assets/bf53c6a0-39a1-4417-823e-42676e72c4e5)
</details>

###### Summon
<details>

All who are summoned have their PID start as `PID_召喚`. For emblems summoned, their PID is `PID_召喚_GID`, sometimes, `PID_召喚_GID_Color` if multiple versions of emblems can be summoned.

For example, `PID_召喚_リーフ_赤`.

Emblems also have things written in the **Summon Emblem** field. You put the GID of the emblem you want summoned there.

What each **Summon Color** represents: ![Summon Color](https://github.com/user-attachments/assets/ab1711d3-82a4-435b-a405-a62309e0e8fd)

What each **Summon Rank** can summon in vanilla: ![Summon Rank](https://github.com/user-attachments/assets/4011fcb5-e37f-403e-a3cb-d5b23336a560)

**Rank 1** - Base class units<br>
**Rank 2** - Advanced class units<br>
**Rank 3** - Emblem units

You can summon your emblem at any rank.

Make sure they have an `AID` set, `AID`'s for Emblems are set as `AID_Person_GID`.<br>Summonable Marth's `AID` is set as `AID_Person_マルス`.
</details>

## [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable)
<details>

Things will make more sense if you click the heading above. You may not need to read this section if you used [Unit Asset/Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) to make your character.

[If you want to make a custom model...](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding)

Many of the fields work in multiple or all Modes but in this guide we'll be describing how the general unit has their Asset Table items.

[List of all fields that require strings & what is used ingame.](https://github.com/thane98/Astra/issues/36)

**Comment** doesn't do anything ingame, but setting one would be a good choice anyway to remember what that specific Asset Table item does.

You also have to assign multiple AssetTable entries for the emblem. If you're incorporating multiple **Changed** fields, don't forget to make entries for the emblem swap partner.

![Asset Table](https://github.com/user-attachments/assets/9aedd421-9342-404b-bb2e-bd0c78f054c9)

You need..
</details>

###### Engage Attack
<details>

Engage Attacks are mostly hardcoded, assuming you haven't made your own, we'll be editing preexisting entries to have proper animations.

For the Engage Attack, search `Asset ID and` of the emblem of whose Engage Attack you copied &/or slightly edited using the top left search bar. Look at the list until you see the `Asset ID` & `エンゲージ技` as an item name.

For example, if I copied/slightly edited Twin Strike for my Engage Attack, I would search Eirika's Asset ID + and.<br>
`エイリーク and`

Click an item that also has `エンゲージ技`.

![Asset Table 2](https://github.com/user-attachments/assets/3c11f554-2918-4e91-88b0-05411292f6cc)

Then click the field with the Asset ID in it, then put ` | AssetID of your added emblem`
For this example, I put `| Ephraim`

![Asset ID To Engage Attack](https://github.com/user-attachments/assets/b5e3a5ad-5521-4cef-b96e-529a3fda828d)

Do this for each entry that also has `エンゲージ技`.
</details>

###### Engage Outfit
<details>

4 entries. Two for males, two for females.

![Asset Table - Engage Outfit - Conditions](https://github.com/user-attachments/assets/48ecfe1b-b7eb-41d1-a088-ab49d920f70e)

If adding new outfit, make sure they're similar to other Engage Outfit entries. If reusing outfit, do the same thing you did with Engage Attack, but instead of **Asset ID**, it's EID_GID. If the **GID** of your emblem was `Ephraim`, it should be `EID_Ephraim`.

| | Mode 1 - Onmap | Mode 2 - Combat |
|-|-|-|
| **女装** | ![oBody female](https://github.com/user-attachments/assets/9806cbc7-9841-414c-aa0f-3669db0f1dc5) | ![uBody female](https://github.com/user-attachments/assets/d65afe77-6c85-4530-ade4-73feea7c847b) |
| **男装** | ![oBody male](https://github.com/user-attachments/assets/bcc144cd-db97-4d6e-aebd-cb1231b61cd8) | ![uBody male](https://github.com/user-attachments/assets/1182eafc-f2fb-4eec-977c-bb5efabe35eb) |

Used [Adjusted Map Zoom and Rotation](https://gamebanana.com/mods/459296) for Mode 1 screenshots.

Videos of all [male](https://youtu.be/pVD6B5-jxWk?list=PL0gkIc2YWlw2f2gqbjfyNY_m5JSVm_gDd) & [female](https://youtu.be/aVO5y5brAME?list=PL0gkIc2YWlw2f2gqbjfyNY_m5JSVm_gDd) engage outfits.
</details>

###### Emblem + Arena
<details>

The emblem themselves need an entry. Both the equippable version and Arena version should be the `Conditions`, for the Mode 2 - Combat entry. Only equippable version needs Mode 1 - Onmap model. If you want the Mode 1 - Onmap model to have a weapon constantly equipped, give that entry a `BodyAnim`.

![Emblem](https://github.com/user-attachments/assets/bad0392e-aab4-4756-9110-a41aaeaf3782)

Made other model invisible through Asset Table edits for visibility in screenshots.

| Mode 1 - Onmap | Mode 2 - Combat |
|-|-|
| ![oBody Emblem](https://github.com/user-attachments/assets/ac732844-3a8f-49e6-8719-a6848d322af0) | ![uBody Emblem](https://github.com/user-attachments/assets/fd96a005-7325-44b4-8105-329a192ceff2) |
</details>

###### Item
<details>

An Asset Table Mode 2 entry for every new item you make. If your item uses a unique model, it needs a unique entry. Otherwise, do what you did with Asset ID, except add `| IID_NewWeapon` OR `| AID_NewWeapon` to the item model you're reusing.
</details>

###### Summon
<details>

In Characters, whatever you set `AID` as for the Summon version of the Emblem becomes the Condition used in Asset Table.

You need two entries, for Mode 1 & Mode 2.
</details>

# [Cobalt Config](https://github.com/Raytwo/Cobalt/wiki/Mods#configuration-file)

Once you're done with all of that, save! 

### [Bond Rings](https://serenesforest.net/engage/weapons-items/bond-rings/) [WIP]
<details>

In regular gameplay, you can only equip either a bond ring or emblem ring, but with the [Bond Rings alongside Emblem Rings (+Support Rings)](https://gamebanana.com/mods/575465), you can equip 1 of both! That mod almost edits every line in Ring.xml, so if you're also editing pre-existing lines & running that mod's Ring.xml, you should know about [this.](https://github.com/Raytwo/Cobalt/wiki/Gamedata-merging)

You don't have to build a new model for your bond ring, but the option does exist. The [FEH bond rings](https://serenesforest.net/engage/miscellaneous/fire-emblem-heroes-bonus/) all have unique ones.

<img src="https://github.com/user-attachments/assets/ffdfc545-27f7-4a4f-a0c2-1f3f66dffa77" />

</details>

## Bond LEVEL UP! Image
<details>

The image's width must be <u>640 pixels wide, 340 pixels high.</u> [Linked](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/213270/) are these images in vanilla. To actually get your image to show in game, follow the below steps.

This section of the guide requires Unity, so you should have the game off to properly see your file ingame. Please follow the instructions of this [guide](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) before you proceed below.

1. Create a `Telop\LevelUp\FaceThumb\Astra - God - Main - ASCII Name.png` folder path.
<img src="https://github.com/user-attachments/assets/9fef9ec5-68c8-4bbe-88cb-28de137f129c" />

2. Put the `Telop` folder in the `Assets\Share\Addressables` folder in Unity's bottom left Project window.
<img src="https://github.com/user-attachments/assets/b570e352-9a4f-4df8-b625-28548048b2b6" />

3. In Unity, go to `Assets\Share\Addressables\Telop\LevelUp\FaceThumb\Astra - God - Main - ASCII Name.png`. You may have noticed that your image size changed. No need to worry since it can be easily changed back. It's because

in **Texture 2D Import Settings**
<br>in **Advanced**
<br>**Non Power of 2** is set to `Nearest`.

Setting it to `None` or changing the **Texture Type** to `Sprite (2D and UI)` will bring the size back to normal. You can change the **Aniso Level** to 1 when the **Texture Type** is `Default` but it doesn't matter.

Have your image match the Inspector settings. The last word in the **Addressable** must match <u>your Astra - God - Main - ASCII Name!</u> Click `Apply` in the bottom right of the Inspector window once you are done.
<img src="https://github.com/user-attachments/assets/6b0c9c69-3a6e-43d7-bb1c-e68087d7a712" />

4. At the top, click `Divine Dragon`, then click `Build` or `Divine Dragon Window`, doesn't matter.
<img src="https://github.com/user-attachments/assets/7cdab190-29c6-4909-ae1b-476053a0b0a6" />

5. Make sure your file paths are set properly. The **Open output folder after build** when checked will open your mod folder in your File Explorer or File Explorer equivalent. The **Use legacy Rust patcher** should only be checked if having it blank didn't build your bundle properly. It's better to have this setting off. For this file, you don't need it on. Click `Build`.
<img src="https://github.com/user-attachments/assets/ffdfc545-27f7-4a4f-a0c2-1f3f66dffa77" />

The output file path should look something like<br>
`C:\Users\user\AppData\Roaming\Ryujinx\sdcard\engage\mods\Emblem Ephraim\Data\StreamingAssets\aa\Switch\fe_assets_telop\levelup\facethumb\ephraim.bundle`

6. If you did everything properly, all that's left is to see if it works ingame.<br>
The person who made the bottom right image is aware it's ugly, there are actual good ones in [Examples.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem/#examples)
<img src="https://github.com/user-attachments/assets/9968eda5-ef5e-47a7-8318-f25aae044ca4" />

</details>

## Emblem Ring
<details>

To give your emblem ring a sprite, read the `Godring` row in [this page's table.](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) Make sure the name of the file matches the <u>Astra - God - Main - ASCII Name</u> you gave it!

This section of the guide requires Unity, so you should have the game off to properly see your file ingame. Please follow the instructions of this [guide](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) before you proceed below.

This example copies an emblem ring already used in the game, but following them anyway will help you understand how to make an original one.

1. At the top, click `Divine Dragon`, hover over `Dumper`, then click `Extract bundles...`
<img src="https://github.com/user-attachments/assets/bb3e0592-f3d7-4d8d-9b41-e03a91d52cb9" />

2.
| Click the following | What some folder names stand for |
|-|-|
| fe_assets_item<br>acc<br>uacc<br>bangle or ring<br>any checkbox that is in a black border, whatever ring most resembles the ring you want your emblem to have. This example has Eirika's selected.<br>After that, in the bottom right click `Extract`, then click `Extract` again.<br>Once it's done extracting, click the `X` in the top right to close the window. | three = Edelgard<br>eirik = Eirika<br>kamui = Corrin<br>leaf = Leif<br>lin = Lyn<br>lueur = Alear<br>siglud = Sigurd |
<img src="https://github.com/user-attachments/assets/ecaba07a-a14d-4086-bb60-f1daa4d8badc" />

3. Go to the `Assets\Share\Addressables\Item\Acc\uAcc\ring` folder. Right click the folder inside, & rename it to the `Astra - God - Main - ASCII Name` you set for your emblem.
<img src="https://github.com/user-attachments/assets/d58665a3-bf26-484e-a564-38054eb93fc2" />

4. Left click the renamed folder, then click `Prefabs`. Right click `uAcc_ring_NameOfDumpedEmblem`, and rename it to `uAcc_ring_[Astra - God - Main - ASCII Name]`.
<img src="https://github.com/user-attachments/assets/0997853c-ad3c-4d05-b91b-8c028124fb66" />

5. Click the renamed file again & in the Inspector window, there's a checkbox beside **Addressable**, click to give it a checkmark. The `**Addressable**` path should be `Item/Acc/uAcc/ring/[Astra - God - Main - ASCII Name]/Prefabs/uAcc_ring_[Astra - God - Main - ASCII Name]`. Click anywhere but the **Addressable** field bar to solidify the edit.
<img src="https://github.com/user-attachments/assets/4c79e25c-82f1-4677-9470-6471a82bd8c8" />

6. Click `Divine Dragon` at the top of the page, then click `Build` or `Divine Dragon Window`.
<img src="https://github.com/user-attachments/assets/202a2c7f-39b7-405a-bf0e-95b35b29e1cd" />

7. Make sure your file paths are set properly. The **Open output folder after build** when checked will open your mod folder in your File Explorer or File Explorer equivalent. The **Use legacy Rust patcher** should only be checked if having it blank didn't build your bundle properly. It's better to have this setting off. For this file, you don't need it on. Click `Build`.
<img src="https://github.com/user-attachments/assets/ffdfc545-27f7-4a4f-a0c2-1f3f66dffa77" />

The output file path should look something like<br>
`C:\Users\user\AppData\Roaming\Ryujinx\sdcard\engage\mods\Emblem Ephraim\Data\StreamingAssets\aa\Switch\fe_assets_item\acc\uacc\ring\ephraim\prefabs\uacc_ring_ephraim.bundle`

8. If you did everything properly, all that's left is to see if it works ingame.
<img src="https://github.com/user-attachments/assets/3a10a6a2-9ca8-4b49-b434-af209532c8f8" />

</details>

## Obtaining emblems

You obtain emblems through Lua scripts. You can use `UnitCreateGodUnit(pid, gid)` or [other methods,](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.mr70n5yxy74c) along with other methods if desired, potentially [custom ones](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-functions) to obtain emblems. You can also obtain emblems through [chapter scripts.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)

It can be through [custom Lua scripts that execute when you enter the somniel.](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-scripts-when-entering-Somniel) [Somniel scripts can't be written in Astra as of writing.](https://github.com/thane98/Astra/issues/32) Example below will grant you an emblem if Chapter 3 is completed and if the emblem currently does not exist.

```
// Lua Script to add "GID_MyEmblem" to the party.
function GetMyEmblem()
// If Chapter 3 is complete (M003) and GodUnit "GID_MyEmblem" does not exist.
   if HubIsCompleteChapter("M003") and GodUnitExists("GID_MyEmblem") == 0 then
        // Create the GodUnit
        GodUnitCreate("GID_MyEmblem")
   end
end
```

M stands for Main, M000-M026 are internal names for Chapters 0-26.<br>
S stands for Side, S001-S015 are internal names for Paralogues 1-15.<br>
G stands for God, God is the internal name for Emblems, G001-G006 are internal names for Divine Paralogues 1-6.<br>
E stands for Evil, the internal name for Fell Xenologue, E001-E006 are internal names for Fell Xenologues 1-6.

[Link](https://fireemblemwiki.org/wiki/List_of_chapters_in_Fire_Emblem_Engage) to list of all chapters. 

## Examples

If you've ever stuck, you can look at these examples.

[KrispyLahe's Emblems](https://gamebanana.com/members/submissions/mods/2612648?_aFilters%5BGeneric_Name%5D=contains%2CEmblem)

[Emblem Haitaka](https://gamebanana.com/mods/653573)

[Emblem Black Knight](https://gamebanana.com/mods/666899)

[Emblem Mia](https://gamebanana.com/mods/570477)

[Emblem Crane](https://gamebanana.com/mods/580329)

[Astral Paralogues](https://gamebanana.com/mods/654022)

###### Credits
<details>

| Contributors | Contributions |
|-|-|
| `triabolical` | Info, Additions |
| `AliceShiki` `Alphys` `Ashai` `Badrack Obabman` `Heritor` `Raytwo` `Sierra` | Info |
</details>