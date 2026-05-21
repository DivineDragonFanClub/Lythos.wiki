Anyone with a Github account can edit any page in both wikis.

[Lip sync,](https://github.com/DivineDragonFanClub/Lythos/wiki/Fixing-Lip-Sync-Animations-for-uHeads) [sound banks,](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Voice-SoundBank) [Bond conversations,](https://github.com/DivineDragonFanClub/Lythos/wiki/Puppet-Files-(Cutscenes)) incorporating a new Emblem Ring & Bond Level Up image, weren't covered.<br>
Likely will be at a later date.

The [Unit Asset/Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) may be of use to you when creating your emblem.

You're likely going to be adding [custom sprites.](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites)

Here's how you make an emblem using Astra.

## God
<details>
Click God in the navbar, then click the 3 dotted button that's at the left edge.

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

Now to explain some of the fields.
</details>

###### Fields
<details>

**MID** - Top bar is name address, bottom bar is name itself. All MID addresses are named as `MGID_NameOfEmblem` so do the same. If you named your emblem `Ephraim`, yours should be `MGID_Ephraim`.

**NickName** determines the background colour when unit with emblem does their Engage Attack animation. If you didn't make one, you can reuse one.<br>
Named as `MGID_H_NameOfEmblem_Nickname`, example, `MGID_H_Marth_Nickname`.<br>
[Video of all Engage Attack animations.](https://youtu.be/u87VXsT_axM)

**ASCII Name** - Many but not all sprite files, such as rings, portraits, & engrave copy the **ASCII Name** so that it shows up in game. If you're adding custom engrave sprites, you should also include a txt file with it. The sprite must be fully white, and the text file will only contain one hex number which colors the sprite ingame. The color inside the text file is written as `#XXXXXX`, replace X with lowercase letters & digits.

You can search for a hex color picker online if you don't like this [one.](https://search.brave.com/search?q=hex+color)

**Asset ID** is used in the Asset Table for the game to pick which Engage Attack animation to use. More on that later.

**Face Icon Name** are for blue & "good" versions of emblems. Corrupted are the same thing except red & "evil" versions of emblems. New face icons are added as [Mapstatus (Godface)s.](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites)

<details>
<summary><strong>Unit Icon</strong></summary>

Sprite of unit. Have it as a unique 3 digit number, just in case. This is used as part of the name in job custom sprites. For icons that show up during Engage, they are named as such, `CharacterIconIDE_GodUnitIcon_EquippedWeapon`.

If El's character icon is `099El`<br>your engaged `E_`<br>the emblem icon equipped is `536Ephraim`<br>but you don't have a weapon equipped `_NoWeapon`, it should be named<br>`099ElE_536Ephraim_NoWeapon`.

You only need to make a `_NoWeapon` icon if you want a unique icon to constantly show, you can make more if you want weapons to show for icons when they are equipped.

![EngageIcon](https://github.com/user-attachments/assets/694a5a4c-a9d4-4774-bd93-ebd65b486700)

There's a table in [Custom sprites](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) that will help you find the proper name for your sprites.
</details>

<details>
<summary><strong>Changed</strong></summary>

Set when you want to have multiple people within an emblem & you want to be able to swap the main emblem character. For every emblem that can swap characters, they must have their own unique set of GIDs. If you're making a copy of the Eirika emblem, you need to create two `GID`s.

This is set for Eirika, for the Night and Day mechanic & for Edelgard. If there is two, you use a skill like Night & Day to switch between characters. If there's at least 3 `PID`s in Changed, at the start of each turn, the Emblem by your side will be randomly set as one of the `PID`s.<br>

<details>
<summary>The skills related to Night & Day:</summary>

![NightandDay](https://github.com/user-attachments/assets/41f7d5c5-874a-40ed-b89e-e7dc100eed7b)
</details>
</details>

<details>
<summary><strong>Link</strong></summary>

Set for Emblem Alear, with Alear's PID written in the field. Enables person written in PID to be able to Engage+ with allies, when you obtain the emblem that allows them to do so.

If you'd like to have your Engage+ emblem show up in your emblem list without being able to equip that emblem, you need to give your emblem the Hero Flag, which is -2147483648. Emblem Alear doesn't need it as it gets added on when the data is proccessed, but your other Engage+ emblems will.

As of writing, you can't add the Hero flag with Astra, you'll need a text editor to do so in the meantime.

Can't inherit skills with Engage+ emblems & units can only increase in bond level through support levels with the unit that can initiate the Engage+.

* None: Bond Level 1
* C: Bond Level 5
* B: Bond Level 10
* A: Bond Level 20
* Pact Ring: Bond Level 21

You can only have one Pact Ring support for each save file. Whoever is the highest in the `Characters` list & has [`SID_主人公`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) in their `Common Skills` is the sole person that can give the Pact Ring.

> **Warning**<br>
> A PID can't be used as the Link for more than one emblem, otherwise your ring inventory will be empty. You can make [code mods](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) to not deal with restrictions in general.
</details>

**Engage Haunt** is only set for Chrom emblems and it refers to Robin's `PID`. Makes character written here show during chain attacks.

**Level** is the Bond Level the emblem joins as for everyone. All the other emblems are set to 1.

<details>
<summary><strong>ForceType</strong></summary>

| Value | Description |
|-|-|
| 0 | Emblem you can equip. |
| 1 | Emblem you can fight against in maps & the arena. |
</details>

If your Emblem is a **Female**, have Female be 1, otherwise leave it as 0.

<details>
<summary><strong>Good Weapon</strong></summary>

Checked for when `紋章士の得意武器` is used a skill check. This is used in [Weapon Sync[+].](https://fireemblemwiki.org/wiki/Weapon_Sync)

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
</details>

**Sort** determines where the emblem is placed in the list of your emblem inventory. The higher the number, the lower you are on that list.

**Engage Count** [refers](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210388/) to the Engage Meter, the light blue things that you get from using staves on allies & attacking. All emblems are set to 7. Its best to set it as 7, to ensure the UI is always accurate.

<details>
<summary><strong>Engage Attack Rampage</strong></summary>

Replaces the Engage Attack when unit is Rampage mode. When unit is in Rampage mode, their Bond Level with the emblem can only increase to 2. All this means in vanilla is that unit gains another weapon, but you can do more than that, whatever Bond Level permits.

Units enter Rampage mode through `Chapter` [`Dispos`](https://github.com/DivineDragonFanClub/Lythos/wiki/Dispos-Enemy-AI#dispos-flags--enums) files. Every unit on map starts in `State0`, which is likely always 0 in vanilla, but can be 1.

After an HP bar is depleted, they enter the next State, `State1`. After another HP bar is depleted, unit reaches `State2`, etc... If the value is 1, the unit goes into Rampage. -1 means they keep the previous state the unit is in. The unit can go back & forth to normal mode, to Bond Level 1, if the next State is 0, then 1 to go to Rampage mode, etc... 

In this gif, in M014.xml, `State0` is 1, & `State2` is 0. Lance/Axe/Tome breaker were added to Bond Level 2's `Synchro Skills`. `GID_M014_敵ベレト`'s Engage Attack Rampage was set to Lodestar Rush. You can use the Time Crystal to turn off the Rampage smoke when unit goes from Rampage mode to normal.

![Rampage](https://github.com/user-attachments/assets/0b6dc8d7-5360-4f18-a1d8-5f809f733f68)

This is empty for every emblem. Ally Team can go into Rampage but can't access Engage skills in general. Player Team can't Rampage.

> **Important**<br>
> When recruiting a unit with an emblem that is affected by Rampage, the latest time you should remove the emblem is the end of the chapter. Keeping this type of emblem will freeze the game if you hover over it via unit when its equipped/emblem ring inventory list, etc...
</details>

<details>
<summary><strong>Engage Attack Link</strong></summary>

Overrides Engage Attack to a version that shows when adjacent to the **Link Emblem** if there is one set, like all DLC emblems except Veronica. If **Link Emblem** not set & Emblem can Engage+ like for Emblem Alear, Engage Attack is overrided when Engage+ link partners are adjacent.

> **Note**<br>
> When emblem can Engage+, has Link Emblem set & Engage+ partners are beside each other when Engage Attack is used, the "Link! Alear & Another Emblem's Bond" will appear even if the unit with the Link Emblem isn't adjacent.

[Link](https://youtu.be/uUpwLcbrAVc) to Emblem Alear Engage Attack Link video.<br>[Link](https://www.youtube.com/@BuffMaister/search?query=Fire%20Emblem%20Engage%20Link) to videos of all the Engage Attack Link effects & animations in vanilla.
</details>

<details>
<summary><strong>GBID</strong></summary>

Every emblem must have a unique **GBID** -- The game use this to manage the bond level, and also, the skills for each level. If a GBID is not unique, something unexpected & bad could happen.

It's named as `GBID_NameOfEmblem`. If your emblem is named Ephraim, you have it as `GBID_Ephraim`.

Emblems that live in the same ring should share the same **GBID** though. Eirika & Ephraim share one, Chrom & Robin share one, & so do Edelgard, Dimitri & Claude.
</details> 

**Grow Table** is set as `GGID_NameOfEmblem`. If you named your emblem `Ephraim, naming this field `GGID_Ephraim` is a good choice. It's basically an emblem's Level Data. More on Level Data later.

**Level Cap** is the Bond Level cap for units. Base Emblems are set to 11. DLC Emblems are set to 99. The actual cap in game is **Level Cap** -1.

<details>
<summary><strong>Unlock Level Cap Var Name</strong></summary>
All base emblems have this.

Their named as `G_JapaneseNameOfEmblem`+ `レベルキャップ解放`<br>
Lucina's is `G_ルキナ` + `レベルキャップ解放`, altogether `G_ルキナレベルキャップ解放`<br>
Lyn's is `G_リン` + `レベルキャップ解放`, altogether `G_リンレベルキャップ解放`

This variable allows the `紋章士外伝_レベルキャップ開放( godName, message )` script function to work.<br>
It releases the Emblem Level Cap.  This is used in Emblem Paralogues scripts to unlock further bond levels.<br>
In Lucina's paralogue it's written as `紋章士外伝_レベルキャップ開放( "ルキナ", "S003" )`<br>[Link.](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.puih27kj3s07)

M000-M026 are internal names for Chapters 0-26.<br>
S001-S015 are internal names for Paralogues 1-15.<br>
G001-G006 are internal names for Divine Paralogues 1-6.<br>
E001-E006 are internal names for Fell Xenologues 1-6.<br>
[Link](https://fireemblemwiki.org/wiki/List_of_chapters_in_Fire_Emblem_Engage) to list of all chapters. 
</details>

**Synchro Bonuses** are usually set in chapter specific versions that buffs specific stats, but can be negative. Emblems you can equip have all of them set to 0.

<details>
<summary><strong>Flags</strong></summary>

**No Added Exp** checked off disables unit from gaining bond level experience with emblem.

**Enable Ring List** checked off will allow you to make rings with the emblem, if there is at least one ring in the emblems list.

<details>
<summary><strong>Unit Icon Darkness & Gauge Darkness</strong></summary>

Checked off will have the emblem use the red "evil" version of the unit icon & engage meter instead. Equippable emblems use regular unit icons & gauges. You should use regular gauges since only regular gauges have the pictures necessary to keep track of the engage meter.

| Unit Icon | Unit Icon Darkness |
|:-:|:-:|
| <img alt="Face_Marth" src="https://github.com/user-attachments/assets/bda692cb-9587-4d6f-939a-1678ce9be9b0" /> | <img alt="Face_MarthDarkness" src="https://github.com/user-attachments/assets/12955c1b-7fbd-4ba6-9565-71e97c1e8077" /> |

| Gauge | Gauge Darkness |
|:-:|:-:|
| <img alt="EngageGauge7_1" src="https://github.com/user-attachments/assets/76e39656-3868-4d92-ab83-27126a141505" /> <img alt="EngageGauge7_7_1" src="https://github.com/user-attachments/assets/85965374-2d1d-45e3-8a01-230a00431437" /> <img alt="EngageCount4_1" src="https://github.com/user-attachments/assets/d9cbc80c-55ae-4753-8ed1-f6d63ffad062" /> | <img alt="DarknessSynchro" src="https://github.com/user-attachments/assets/4fb3c069-01c1-4021-9cdf-e44119ec0c53" /> <img alt="CountMaxEffectRed" src="https://github.com/user-attachments/assets/0cba5db1-f31e-41e1-befc-aa8070a5a3b5" /> <img alt="DarknessRampage" src="https://github.com/user-attachments/assets/cf42426e-3179-44d8-bd90-6ec674dd3b5d" /> |
</details>

Only **Engage Weapons** is checked off for Tiki. When checked off, unit is only allowed to attack with engage weapons when engaged.

<details>
<summary><strong>Armlet</strong></summary>

Checked off for DLC Emblems. Removing it will affect DLC emblems. While removed, emblem thumbnails use their bond ring version instead if they have it. Veronica uses the Lythos symbol for her thumbnail. It will also make their bracelets invisible, & choosing to polish them will blackout the screen, softlocking the game.

> **Important**<br>
> If your emblem is within a bracelet, you should check this off to avoid these issues.
</details>
</details>

<details>
<summary><strong>AI Engage Attack Type</strong></summary>
Allows AI units equipped with emblems online to use the correct engage attack. Match the value with whatever engage attack most resembles the one for your custom emblem.

| Value | Term | Emblem |
|-------|------|--------|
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
</details>

Now that you're finished, duplicate the item onto `相手NameOfEmblem`. Make sure they have these differences.

| Equip | Arena |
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

**Aptitude** is proficiencies gained during that level. You can learn multiple proficiencies in a level. Click [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) to see which numbers grant which proficiency.

> **Important**<br>
> Do not have Aptitude above 0 for the Level you set in Main. Having the emblem give proficiencies in the same Bond Level the Emblem joins as will cause the game to freeze when you equip that emblem.

**Aptitude Cost Weapon** is usually set to 100 when a specific proficiency is gained, but unknown what it actually does. If gaining Sword proficiency, set Aptitude Cost Sword to 100 to be safe, etc...

**Flags**<br>
1 - Enables Inheritance for unit. Doesn't work if set before Level 5. Flag set in Level 5.<br>
2 - Reduces number of engage meter charges needed to Engage by 1. Flag set in Level 11.<br>
4 - Allows for unit to stay engaged for 1 more turn. Flag set in Level 20.

Usually emblems follow a pattern of Level 1, 10, & 15 each granting a new Engage Weapon units can used when they reach those Bond Levels.

Once you are done with Level Data, use Insert Below to put it at the bottom.
</details>
</details>

## Items
<details>

Add another item like you did before.

![Items](https://github.com/user-attachments/assets/9001b20f-e188-475b-a92d-fb6f3b2425c2)

This is what an engage item typically looks like. There is more data you can edit if you scroll down.

![Engage Item](https://github.com/user-attachments/assets/30b09483-ba59-4895-acd8-f6c35b2f5ab7)

Make sure the `Rare`, `Cannot Trade` & `Engage` are checked off. `Rare` means you can't discard or sell the weapon.

For every item your emblem can grant during Engage, you must create another copy of it, and have it look like this.

![Solo Item](https://github.com/user-attachments/assets/20f444e6-ce53-4692-9a1d-3d11d61d7361)

Make sure you uncheck `Engage`.

> **Important**<br>
> The solo weapon is used for the Arena. If it does not exist & it's ID doesn't end in `_通常`, the game will softlock if you choose to fight the emblem in the arena.

You also use this weapon if you want to fight the emblem in a paralogue or if you want the emblem to summon with the weapon.

Once you're done making your items, you can put in the God Level Data section.

> **Important**<br>
> An emblem can't give more than 3 Engage items at a time. If an Emblem gives more than 3 Engage items at a time, the game will freeze if you equip that emblem.
</details>

## Characters
<details>

![Characters](https://github.com/user-attachments/assets/b93f99c5-7c73-423b-89b2-13041abd6a65)

You'll need at least 1 version of your emblem, for the Arena. You can make two more, if you want to be able to fight the emblem like in a paralogue, & if you want to be able to summon it.

<details><summary>If you want, you can have an icon specifically for your emblem. Characters icon are named as:</summary>

| Male | Female |
|-|-|
| `CharacterIconID_ClassUnitIcon(M)_EquippedWeapon`<br> ![Male Alear](https://github.com/user-attachments/assets/5235c3b9-e997-40d2-992f-b95e882720d5) | `CharacterIconID_ClassUnitIcon(F)_EquippedWeapon`<br> ![feMale Alear](https://github.com/user-attachments/assets/2eb69eda-4a77-439c-822c-1d6748d4aa09) |
</details>

Rosado uses female icons/bodies/animations because he has the [Crossdress Flag enabled in Characters.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#core)

The ClassIconWeapon field is usually set as `NoWeapon`, but can set to a different default icon if desired.

Your emblem will usually be in a unique class, so there icon will be named something like:<br>`536Ephraim_536Ephraim_NoWeapon`.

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

| | Mode 1 - Map | Mode 2 - Combat |
|-|--------------|-----------------|
| **女装** | ![oBody female](https://github.com/user-attachments/assets/9806cbc7-9841-414c-aa0f-3669db0f1dc5) | ![uBody female](https://github.com/user-attachments/assets/d65afe77-6c85-4530-ade4-73feea7c847b) |
| **男装** | ![oBody male](https://github.com/user-attachments/assets/bcc144cd-db97-4d6e-aebd-cb1231b61cd8) | ![uBody male](https://github.com/user-attachments/assets/1182eafc-f2fb-4eec-977c-bb5efabe35eb) |

Used [Adjusted Map Zoom and Rotation](https://gamebanana.com/mods/459296) for Mode 1 screenshots.

Videos of all [male](https://youtu.be/pVD6B5-jxWk?list=PL0gkIc2YWlw2f2gqbjfyNY_m5JSVm_gDd) & [female](https://youtu.be/aVO5y5brAME?list=PL0gkIc2YWlw2f2gqbjfyNY_m5JSVm_gDd) engage outfits.
</details>

###### Emblem + Arena
<details>

The emblem themselves need an entry. Both the equippable version and Arena version should be the `Conditions`, for the Mode 2 - Combat entry. Only equippable version needs Mode 1 - Map model. If you want the Mode 1 - Map model to have a weapon constantly equipped, give that entry a `BodyAnim`.

![Emblem](https://github.com/user-attachments/assets/bad0392e-aab4-4756-9110-a41aaeaf3782)

Made other model invisible through Asset Table edits for visibility in screenshots.

| Mode 1 - Map | Mode 2 - Combat |
|--------------|-----------------|
| ![oBody Emblem](https://github.com/user-attachments/assets/ac732844-3a8f-49e6-8719-a6848d322af0) | ![uBody Emblem](https://github.com/user-attachments/assets/fd96a005-7325-44b4-8105-329a192ceff2) |
</details>

###### Item
<details>

An Asset Table Mode 2 entry for every new item you make. If your item uses a unique model, it needs a unique entry. Otherwise, do what you did with Asset ID, except add `| IID_NewWeapon` to the item model you're reusing.
</details>

###### Summon
<details>

In Characters, whatever you set `AID` as for the Summon version of the Emblem becomes the Condition used in Asset Table.

You need two entries, for Mode 1 & Mode 2.
</details>

Once you're done with all of that, save!

## Ring
<details>

Astra is not used in this section. You can likely use Unity for this section, & this section will likely have instructions for Unity but for now, these instructions are for [UABEAvalonia.](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools#uabea-and-uabeanext) If you want to be able to polish your emblem's ring, you can create a new ring, or you can copy paste another ring. The following assumes you're copy pasting another ring.

1. Choose which ring you'd like to copy. Here's a [video](https://youtu.be/JnTE9wFMcCI) of what they all look like during ring polish.

2. If you choose a base emblem ring to copy, make a folder path that looks like this: `Data\StreamingAssets\aa\Switch\fe_assets_item\acc\uacc\ring\nameofemblem\prefabs`, replace `nameofemblem` with the name of your emblem.<br><br>If you chose a DLC emblem ring to copy, make a folder path that looks like this: `Data\StreamingAssets\aa\Switch\fe_assets_item\acc\uacc\bangle\nameofemblem\prefabs`, replace `nameofemblem` with the name of your emblem.

3. Put that folder path in your mod folder.

4. In `prefabs` folder, copy paste ring of your choice.

5. Open UABEAvalonia & place copy pasted ring in window.

6. Select Memory. ![6](https://github.com/user-attachments/assets/b327802a-eeff-4d52-a0fd-b23160e29fdd)

7. Select Info.

8. Click the name bar until the arrow is pointing up.

9. Find GameObject u_Acc_ring_Nameofemblem, click on it, then click Edit Data. ![9](https://github.com/user-attachments/assets/2884523b-5e1c-4373-8d94-a8c426b6be59)

10. Change whatever's at the end of `u_Acc_ring_` to the name of your emblem, then click OK. ![10](https://github.com/user-attachments/assets/9f94eaed-8ce3-454b-9835-70cb9ef95dee)

11. Now click the bundle then click Edit Data. ![11](https://github.com/user-attachments/assets/ba4bc490-3cac-4031-90a4-c530dc2d3ee1)

12. Find `Data\StreamingAssets\aa\Switch\fe_assets_item\acc\uacc` in Edit Data window, rename it, then click OK. ![12](https://github.com/user-attachments/assets/ed3423f0-6a09-4ccc-bdd4-d27bb34e264f)

13. To the top left, click File, then Save. This window should pop up. ![MessageBox](https://github.com/user-attachments/assets/8e2efb5b-213a-449f-ae1b-92c0d0b9d680)

14. Close the window. In the initial window click Rename, rename it to something different, then click OK. ![Rename Window](https://github.com/user-attachments/assets/61951d75-6944-4fa8-80ab-9c4dba15d275)

15. In the top left, click File, then Save, save the file as `uacc_ring_nameofemblem` if base ring was copied, `uacc_bangle_nameofemblem` if DLC ring was copied.

16. Close program & move old ring out of folder.

> **Note**<br>
> If you don't hover the original ring when choosing to polish a ring, during ring polish, the added ring will be invisible. However there's no more softlock.
</details>

## Obtaining emblems

You obtain emblems through Lua scripts. You can use `UnitCreateGodUnit(pid, gid)` or [other methods,](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.mr70n5yxy74c) along with other methods if desired, potentially [custom ones](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-functions) to obtain emblems.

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

`VariableGet` checks for variable, `VariableEntry` is used for new variables. Both are used so the emblem is only obtained once.

<details>
<summary>Script names for chapters & link to list of all chapters.</summary>

M000-M026 are internal names for Chapters 0-26.<br>
S001-S015 are internal names for Paralogues 1-15.<br>
G001-G006 are internal names for Divine Paralogues 1-6.<br>
E001-E006 are internal names for Fell Xenologues 1-6.<br>
[Link](https://fireemblemwiki.org/wiki/List_of_chapters_in_Fire_Emblem_Engage) to list of all chapters. 
</details>

You can also obtain emblems through [chapter scripts.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)

## Examples

If you've ever stuck, you can always look at these examples.

[Emblem Mia](https://gamebanana.com/mods/570477) [Emblem Shez](https://gamebanana.com/mods/559134) [Emblem Reinhardt](https://gamebanana.com/mods/508234) [Emblem Ophelia](https://gamebanana.com/mods/609044) [Astral Paralogues](https://gamebanana.com/wips/92384)