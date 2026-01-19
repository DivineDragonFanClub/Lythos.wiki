<details>Work in progress, anyone with a Github account can edit any Lythos Wiki page!

[Lip sync,](https://github.com/DivineDragonFanClub/Lythos/wiki/Fixing-Lip-Sync-Animations-for-uHeads) [sound banks,](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Voice-SoundBank) [Support conversations,](https://github.com/DivineDragonFanClub/Lythos/wiki/Puppet-Files-(Cutscenes)) weren't covered.<br>
Likely will be at a later date.

The [Unit Asset/Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) may be of use to you when creating your unit.

You're likely going to be adding [custom sprites.](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites)

Here's how you make a unit using Astra.</details>

# Characters
<details><details>

Click `Characters` in the nav bar, then click the grey square with 3 dots, then click add item.

![Characters](https://github.com/user-attachments/assets/b93f99c5-7c73-423b-89b2-13041abd6a65)

Naming it `PID_NameOfNewUnit` (replace `NameOfNewUnit` with actual name) is a good choice.

Now to explain some of the fields.</details>

##### Fields
<details>

###### Top Right Stats
<details>

**Offsets** are basically join stats modifiers. N stands for Normal, H stands for Hard, & L stands for Lunatic, which is named Maddening ingame.

**Limits** are [class stat cap modifiers.](https://serenesforest.net/engage/characters/maximum-stats/) For example, if the HP cap for a class is 50, but the character has an HP limit of 1, the cap for that character would be 51.

The above & the personal/class [growths](https://fengage-calc.vercel.app/) & [class bases](https://serenesforest.net/engage/classes/base-stats/) determine the official join stats of your character. You can download this [spreadsheet](https://docs.google.com/spreadsheets/d/1v7WQyuRc3u4EoYopM2Xx8K0-C_uhWwdNcYMeU9Z5-gI/edit?usp=sharing) to calculate the bases of your unit.</details>

###### Core
<details>

**Name** is the name of your character. All name addresses start as `MPID_` & ends usually in the name of the character.<br>If your character is named `Alear`, naming the address as `MPID_Alear` is a good choice.<br>If unit doesn't have **Characters - Name**, unit will use **Classes - Name**.

**Help** is the description that shows when you hover over the **Name** of the character. All help addresses start as `MPID_H_` & ends usually in the name of the character.<br>If your character is named `Alear`, naming the address as `MPID_H_Alear` is a good choice.

**FID** starts as `PID_` & it must be unique. Other files in the game can use this ID. It ends usually in the name of the character.<br>If your character is named `Alear`, naming the address as `PID_Alear` is a good choice.

**AID** starts as `AID_`, generic enemies & summons have it set so [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable) can use it later. It ends usually in the name of the character.<br>If your character is named `Alear`, naming the address as `AID_Alear` is a good choice.
<details><summary><strong>Icon ID</strong> is used for sprites.</summary>

| Male | Female |
|-|-|
| `CharacterIconID_ClassUnitIcon(M)_EquippedWeapon`<br> ![Male Alear](https://github.com/user-attachments/assets/5235c3b9-e997-40d2-992f-b95e882720d5) | `CharacterIconID_ClassUnitIcon(F)_EquippedWeapon`<br> ![feMale Alear](https://github.com/user-attachments/assets/2eb69eda-4a77-439c-822c-1d6748d4aa09) |
</details>

**Army** name always starts as `BID_`. [Achieve.xml](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) searches for it to track how many units are defeated until you can officially receive the bond fragments.

The **Class** set here is the class the unit will join in. [Advanced **Class**es](https://fe17.triangleattack.com/classes#advanced) **Internal Levels** are set to 0 but can be [changed.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#optional) **Class**' **Internal Level** will be added to character's **Internal Level** if character's **Internal Level** is 0. More on **Internal Level** later.

**Gender**, **Nation**, & **Age** affect [cooking.](https://serenesforest.net/engage/somniel/cafe-terrace/dish-titles/)<br>Only [5 skills](https://serenesforest.net/engage/miscellaneous/skills/#personal) in vanilla [check](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) for gender, those being Fairy-Tale Folk, Admiration, Knightly Escort, Stunning Smile & Disarming Sigh.<br>If you have [Skill Commands Plugin](https://gamebanana.com/mods/574346) installed, you can check for a unit's **Nation**.

[**Birthday**](https://fireemblemwiki.org/wiki/Birthday#Fire_Emblem_Engage) only affects gift giving.
<details><summary><strong>Flags</strong></summary>

| Actual Astra Preview (as of writing) | Edit |
|-|-|
| ![Character Flags - Astra Preview](https://github.com/user-attachments/assets/231e78c0-76f2-4301-b94f-0b813986fef2) | ![Character Flags - Astra Preview - Screenshot Edit](https://github.com/user-attachments/assets/58f3550b-b4cd-47a3-80c0-dda99ceb5246) |
 
**Playable** must be checked for units that can be recruited to Player Team. Otherwise unit won't show up when they join Player Team.

**BelongName** is unused & effect unknown. Related to **Army**?

**Talent** is unused & effect unknown.

**IgnoreJobSkillRemove** is only set to one character in vanilla, `PID_E003_異形兵強_マージカノン`. Effect unknown.

**DarkWarp** is set for Chapter 26 enemies, Divine Paralogue enemies, Fell Xenologue 3, 5 & 6 enemies. If unit is hit by any [transport staff,](https://fireemblemwiki.org/wiki/Staff#Transport_staves) unit's map animation will be red instead.

**CrossDress** is set to all versions of Rosado. Character wears the clothes of the opposite gender instead.

**Corrupted Emblem** isn't actually Corrupted Emblem. It makes the character info on map UI is hidden, used for Chapter 22 Emblems.

**Alear Copy?** isn't actually Alear Copy. It allows the character to use the name the player put for Alear, used for Chapter 0 & Chapter 24 Alear.

**SummonWarp** is set for no one. If unit is hit by any [transport staff,](https://fireemblemwiki.org/wiki/Staff#Transport_staves) unit's map animation will have a yellow aura animation instead when unit is on different tile. If unit also has **Dark Warp** checked, **Dark Warp** map animation will play instead.</details></details>

###### Stats
<details>

**Level** & **SP** set here is what the unit will join with. **Level** + **Internal Level** = Total Level. The higher the Total Level the lower the exp gain.
<details><summary><strong>Primary Weapons</strong> & <strong>Secondary Weapons</strong> determine the unit's proficiencies, which is used for reclassing.</summary>

[Link](https://fireemblemwiki.org/wiki/Proficiency) to more info regarding proficiencies.<br>
Primary = blue & innate. Secondary = white & usually gained through emblems.<br>
Don't check the same weapon type for both Primary & Secondary Weapons, it's unnecessary.

![Profs](https://github.com/user-attachments/assets/8240f996-b284-4dba-b91c-b4f7d54b7ff4)</details>

<details><summary><strong>Auto Grow Offsets</strong></summary>

![Auto Grow Offsets](https://github.com/user-attachments/assets/dbd3ce9e-3a96-4f93-b5cb-ee2ee260e3ca)

This is an edit, actual values within gray squares are integers.

These offsets are only applied to bases of units that have their **Asset Force** set to 1. More on that later.</details>

**Attrs** - If foe has SID which **Skills - [Efficacy - Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums)** matches **Attrs**, damage by foe is multiplied by **Skills - [Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) - Value**, which is usually 3. Specific [skill commands,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) UnitAttributeCommand down to MorphAttributeCommand check for it.</details>

###### Skills
<details>

**Common** are skills unit will have in all difficulties. <br>**Normal** are skills unit will have in Normal difficulty.<br>**Hard** are skills unit will have in Hard difficulty.<br>**Lunatic** are skills unit will have in Maddening difficulty.

If unit has multiple SIDs, personal skill that has visible [IconLabel](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#iconlabel) must always be on top so it shows in the ingame UI.<br>If unit has SIDs in `Common`, having it set in other sections isn't needed, it's just for the picture.

![Skills](https://github.com/user-attachments/assets/4bca13e9-2749-47a4-87b2-a616bbca87ee)</details>

###### Items
<details>

**Drop Item** likely drops items but how is unknown. Does it even work ingame?<br>**Drop Ratio** is the chance to drop the item out of 100.

The items within **Inventory** is what the unit will have when they appear in a chapter or join. If a unit has items in a chapter but it doesn't show in the **Characters - Inventory** section, it's because they have items set in their **Chapter - Dispos** & vice versa.</details>

###### Misc.
<details>

**Die** is set for the Fell Xenologue versions of Nel, Zelestia, Gregory & Madeline.

**Support Category** is the [support bonus group](https://serenesforest.net/engage/characters/support-bonus/) the unit falls under. Select **Reliance** in the navbar to edit supports bonuses & support exp. [You can also edit supports with a custom file,](https://github.com/Raytwo/Cobalt/wiki/Additional-supports) [as of writing not with Astra.](https://github.com/thane98/Astra/issues/37)

**Combat Music** is the track that plays when unit enters combat. If the unit doesn't get back into combat for 2 turns, the background music reverts back to how it was before.<br>[Link](https://github.com/bnnm/wwiser-utils/blob/master/wwnames/Fire%20Emblem%20Engage%20(Switch).txt) to titles of sound clips that can be used here.<br>[To make your own background music...](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-BGM-SoundBank)

<details><summary><strong>Exist Die</strong></summary>

**Chapter** is set for Clanne, Framme, Celine, Alcryst, Fogado, Hortensia, Mauvier. Also set for `PID_M021_異形兵_マージナイト` but may have been an accident by the game devs?

**Timing** - If at least 1 & unit dies during a [main chapter,](https://fe17.triangleattack.com/chapters) allows unit to be present in post battle exploration & in the Somniel forever. If they die outside a main chapter, they're gone forever.<br>When unit's HP turns to 0 during battle outside of Arena, unit will be forced to play the **Idle Dying** Anim instead of the **Die B/L/R** anim, defined in the `Anim Set` section.<br>**Die B/L/R** anim will play when chapter in field has been reached.

`1 - Begin` means **Die B/L/R** anim will play instead of **Idle Dying** during chapter in field & after its been completed.<br>
`2 - End` means **Die B/L/R** anim will play instead of **Idle Dying** when chapter in field has been completed.<br>
`3 - Chapter` effect unknown. Does it even do anything?<br>
`4 - Eternal` means **Idle Dying** anim will always play.
<details><summary>This is who has what <strong>Exist Die Timing & Chapter</strong> in vanilla.</summary>

| `0 - None` | `1 - Begin` | `2 - End` | `3 - Chapter` | `4 - Eternal` |
| - | - | - | - | - |
| Everyone else.<br>`PID_M021_異形兵_マージナイト` `CID_0` | Hortensia - Chapter 16<br>Mauvier - Chapter 22 | Clanne & Framme - Chapter 3<br>Céline - Chapter 5<br>Alcryst - Chapter 11<br>Fogado - Chapter 13 | No one. | Vander<br>Alfred<br>Diamant<br>Ivy<br>Timerra<br>Veyle  |
</details></details>

If **BMap Size** greater than 1, unit is immune to smash & terrain bonuses/penalties. **BMap Size** times itself is how many tiles unit takes up in map.
<details><summary><strong>No Level Up Dialogue</strong> is set for the following units:</summary>

`PID_M010_異形兵_モリオン`<br>
`PID_M014_オルテンシア`<br>
`PID_M017_異形兵_ハイアシンス`<br>
`PID_M023_セピア`<br>
`PID_M023_グリ`<br>
`PID_M024_リュール`<br>
`PID_M025_ルミエル`

Prevents the level dialogue from showing up for people fighting against unit using PIDs.</details>

<details><summary><strong>Asset Force</strong></summary>

Unknown what it actually does other than enable **Auto Grow Offsets** if set to 1.

0 is set for units that can be recruited into Player Team.<br>1 is set for red Enemy Team units.<br>2 is set for Ally Team, yellow Enemy Team & Animals that can stay in the Somniel.</details></details></details></details>

## Optional
<details>

### Personal weapons
<details>

If you want, you can make a weapon only your custom unit can use. Here's how to do that.

###### Skills
<details>

First you're going to need to add an SID.

In the navbar, click `Skills`, click the gray square with 3 dots in the top left after, then click `Add Item`.

![Add Skills](https://github.com/user-attachments/assets/0059c4c1-ae66-4711-b416-59083370f519)

Naming the SID `SID_CanEquip_NameOfNewWeapon` (replace `NameOfNewWeapon` with actual name) is a good choice.

After you're done, click `Copy`.

![Click Copy](https://github.com/user-attachments/assets/717cedd5-a7c2-48da-ab09-022e2fbd2742)</details>

###### Characters
<details>

Go back to Characters, select your custom unit then paste the SID into field[s] of choice.

![SID to Characters](https://github.com/user-attachments/assets/96b8f2e2-e3e4-40f4-a087-8aca69a952d9)</details>

###### Items
<details>

Add another item like you did before.

![Items](https://github.com/user-attachments/assets/9001b20f-e188-475b-a92d-fb6f3b2425c2)

Naming it `IID_NameOfNewWeapon` (replace `NameOfNewWeapon` with actual name) is a good choice.

Inside the **Equip Condition**, put the SID you just made in it's field.

![SID to Items](https://github.com/user-attachments/assets/0d97478b-94e4-46b3-8ea1-a6b081c2814a)

Now only units with the specific SID you made can equip the new weapon.

If you'd like to be able to [transform as a Dragon during battle](https://youtu.be/WYTRDmim3rs) with your personal weapon, check the Dragon **Flag**.<br>
If you'd like to have [cannonball animations during battle](https://youtu.be/LwbWz3-zLas?t=18) with your personal weapon, check the Cannonball **Flag**.<br>
If you'd like to have breath animations during battle with your personal weapon, check the Breath **Flag**. [Some of these weapons](https://fe17.triangleattack.com/weapons/other) use breath animations.</details></details>

### Classes
<details><details>You can also give your unit a unique class if you'd like.

Add a new class like how you did before.

![Add Class](https://github.com/user-attachments/assets/74394723-0aca-4361-ad4b-04a31188a7b0)

Now to explain the fields.</details>

##### Fields
<details>

###### Top Right Stats
<details>

**Limits** are [class stat caps.](https://serenesforest.net/engage/classes/maximum-stats/) For example, if the HP cap for a class is 50, but the character has an HP limit of 1, the cap for that character would be 51.

[**Bases**](https://serenesforest.net/engage/classes/base-stats/)

**Base Growths** are growths just for the red & yellow Enemy Team units, used to calculate their stats.
<details><summary><strong>Diff Growths</strong> are added to <strong>Base Growths.</strong></summary>

**Diff Growths (N)** are applied to Normal difficulty.<br>
**Diff Growths (H)** are applied to Hard difficulty.<br>
**Diff Growths (L)** are applied to Maddening difficulty.</details>

The above & character [growths](https://fengage-calc.vercel.app/) & offsets determine the official join stats of your character. You can download this [spreadsheet](https://docs.google.com/spreadsheets/d/1v7WQyuRc3u4EoYopM2Xx8K0-C_uhWwdNcYMeU9Z5-gI/edit?usp=sharing) to calculate the bases of your unit.</details>

###### Core
<details>

**Name** is the name of your class. All name addresses start as `MJID_` & ends usually in the name of the class.<br>If your class is named `Prince`, naming the address as `MJID_Prince` is a good choice.<br>If unit doesn't have **Characters - Name**, unit will use **Classes - Name**.

**Help** is the description that shows when you hover over the **Name** of the class. All help addresses start as `MJID_H_` & ends usually in the name of the class.<br>If your class is named `Prince`, naming the address as `MJID_H_Prince` is a good choice.

**Rank** determines if the class is [Base](https://fe17.triangleattack.com/classes#base) or [Advanced](https://fe17.triangleattack.com/classes#advanced). A class set as [Base,](https://fe17.triangleattack.com/classes#base) can be [Special](https://fe17.triangleattack.com/classes#special) depending on the class' **Max Level**. More on that later.<br>There are some [skill commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) that check for this. [Skill Commands Plugin](https://gamebanana.com/mods/574346) affects those skill commands.
<details><summary><strong>Style</strong></summary>

Sets the [class type.](https://fe17.triangleattack.com/classes) Some [engage skills](https://fe17.triangleattack.com/skills#engage_skill) & [engage attack skills](https://fe17.triangleattack.com/skills#engage_attack) are affected by class type, which is granted through [Class Skill Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#class-skill-attributes) fields. The [skill commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) that check for **Style** are CheckClassTypeCommand down to DragonClassTypeCommand.

There are 7 preset **Styles** a class can fall under.
```
スタイル無し // None class type
連携スタイル // Backup class type
騎馬スタイル // Cavalry class type
隠密スタイル // Covert class type
重装スタイル // Armored class type
飛行スタイル // Flier class type
魔法スタイル // Mystical class type
気功スタイル // Qi Adept class type
竜族スタイル // Dragon class type
```
</details>

<details><summary><strong>Short Name</summary></strong>No effect in game & is just in files to make it easier to search for classes when game was developing?

Here who has what in vanilla & what each **Short Name** likely stands for.

| `Arc`her | `Arm`or | `B`arbari`an` | `Bra`ve | `Fig`hter | `Lord` | `Mag`e | `Mer`cenary | `Peg`asus `K`night | `Pri`est | `Sold`er | `So`ldier `K`night | `Thi`ef |
| - | - | - | - | - | - | - | - | - | - | - | - | - |
| Archer | Sword/Lance/Axe Armor | Barbarian | Successur (Base & Advanced)<br>Hero<br>Roy/Leif/Ike/Byleth/Corrin Emblem | Axe Fighter | Dragon Child/Divine Dragon<br>Fell Child<br>Great Fell Dragon (Sombron) | Mage | Sword Fighter | Sword/Lance/Axe Flier | Martial Monk | Lance Fighter | Sword/Lance/Axe Cavalier | Thief |

</details>

**Sort** - Effect of field is shown when you select Inventory, a unit next, then Change Class. This affects where the class is placed in the class change list. The higher the **Sort**, the lower it's placed in the list.
<details><summary><strong>Flag</summary></strong>

**Can Class Change** checks allows character to use items with [UseTypes 23-25 & 40-41](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags) with that class.

**Common Class** checked means anyone can class change into that class. Unchecked means that the unit must join or be in that class tree to be able to reclass to it later if they switch classes after unit joins.

**Female Only** means that characters whose **Gender** is set to Female are the only ones that be in that class. [Male Locked Classes](https://gamebanana.com/mods/593718) allows classes to only be for Males.

**Can Appear in Encounters** checked means that foes can be in that class in skirmishes.</details>

**Attrs** - If foe has SID which **Skills - [Efficacy - Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums)** matches **Attrs**, damage by foe is multiplied by **Skills - [Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) - Value**, which is usually 3. Specific [skill commands,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) UnitAttributeCommand down to MorphAttributeCommand check for it.</details>

###### Stats
<details>

**Move Type** - [Click JobData.MoveType to learn more.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#jobdata)

**Max Level** is the level cap. If class is [Base](https://fe17.triangleattack.com/classes#base) **Rank** & **Max Level** is greater than 20, class becomes [Special](https://fe17.triangleattack.com/classes#special) rank.

**Internal Level** is added to the units **Internal Level**. **Level** + **Internal Level** = Total Level. The higher the Total Level the lower the exp gain.

**[Advanced Class](https://fe17.triangleattack.com/classes#advanced) 1** & sometimes **[Advanced Class](https://fe17.triangleattack.com/classes#advanced) 2** are set using JIDs for **[Base Classes.](https://fe17.triangleattack.com/classes#base)** When unit join in **[Base Class](https://fe17.triangleattack.com/classes#base)**, this allows unit to use items like Master Seal to class change to either class. [Link](https://fireemblemwiki.org/wiki/List_of_classes_in_Fire_Emblem_Engage) to class chart that lets you easily see original class trees (click Changes to).
<details><summary><strong>Base Class</strong> is set for classes that are Advanced.</summary>

It uses name addresses. The name addresses can be found either in the Classes section or in the Text section, when you search for `Sortie` in the top left field bar.

![Text Sortie Class Change](https://github.com/user-attachments/assets/e05d7e35-636a-4ecd-800f-f64492444213)

For **[Advanced classes](https://fe17.triangleattack.com/classes#advanced)** which **[base classes](https://fe17.triangleattack.com/classes#base)** have multiple versions, like Sword/Lance/Axe only armors, they use the above messages, their names following a <br>`Weapon1/Weapon2... Class` format.</details></details>

###### Weapons
<details>

**Magic** = [Tomes.](https://serenesforest.net/engage/weapons-items/tomes/)<br>
**Fist** = [Arts.](https://serenesforest.net/engage/weapons-items/arts/)<br>
[**Special** weapons](https://serenesforest.net/engage/weapons-items/special-weapons/) may require unit to have [specific skill](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) in order to equip them.<br>
**Tool** = [Items.](https://serenesforest.net/engage/weapons-items/items/) Setting to 1 will allow class to use [items with `Kind 10`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#itemdata)

| Left fields | Right fields |
| - | - |
| Sets which [proficiencies](https://fireemblemwiki.org/wiki/Proficiency) are required to change into that class except Tool. Even though Astra as of writing lets values be more than 0, 1, 2 or 3, they can only be those values. Those values each do different things.<br><br>0 means you don't need to it change into that class.<br><br>1 means you need that [proficiency](https://fireemblemwiki.org/wiki/Proficiency) to change into that class, & if that class has multiple versions you can reclass into, all of them can use those weapons.<br><br>2's are set to more than one weapon type. When accessing the class change list, there will be a copy for every weapon type that is set to 2.<br><br>List of classes in vanilla that have weapons set to 2:<br>`JID_ブレイブヒーロー // Hero`<br>`JID_ボウナイト // Bow Knight`<br>`JID_ジェネラル // General`<br>`JID_パラディン // Paladin`<br>`JID_ウルフナイト // Wolf Knight`<br>`JID_マージナイト // Mage Knight`<br>`JID_グリフォンナイト // Griffon Knight`<br><br>3's are set to more than one weapon type. When accessing the class change list, there will be a copy for every weapon type pair combination that is to 3.<br><br>List of classes in vanilla that have weapons set to 3:<br>`JID_グレートナイト // Great Knight`<br>`JID_ドラゴンナイト // Wyvern Knight` | These fields set the max weapon level the class can normally wield. If a max weapon level is `_+` that means if unit has a primary [proficiency](https://fireemblemwiki.org/wiki/Proficiency) in that area, the unit will be able to wield weapons a level higher than normal.<br><br>For example, if a class had A+ max weapon level for swords, but a character has a primary [proficiency](https://fireemblemwiki.org/wiki/Proficiency) in swords, they would be able to equip up to S rank swords if changed into that class.|
</details>

###### Skills
<details>

**Skills** - SIDs from the `Skill` section go here. Class will have those skills.

**Learned Skill** - SIDs from the `Skill` section go here.<br>If class is [Advanced,](https://fe17.triangleattack.com/classes#advanced) skill will be learned at level 5. If class is [Special,](https://fe17.triangleattack.com/classes#special) skill will be learned at level 25.<br>You can change the learn level with the [Instant Learn Class Skills](https://gamebanana.com/mods/472751) mod.<br>Normally when you learn a class skill, you can't keep it if you reclass, but you can with the [Learn Class Skill Plugin.](https://gamebanana.com/mods/525640)

**Lunatic Skill** is for enemies only? This skill will only be applied in Maddening difficulty.</details>

###### Items
<details>

**Class Change Items** is empty for every class. Unknown what it does.

**Unique Items** are the items the class will have in their inventory when starting Fell Xenologue chapters.</details>

###### Visuals
<details>

**AID** is the ID of the class that is used in the Asset Table. Always starts as `AID_` & usually ends in the class name.<br>If you named your class `Prince`, it'd be a good choice to name it `AID_Prince`.
<details><summary><strong>Icon (M)</strong> & <strong>Icon (F)</strong> are used for sprites.</summary>

| Male | Female |
|-|-|
| `CharacterIconID_ClassUnitIcon(M)_EquippedWeapon`<br> ![Male Alear](https://github.com/user-attachments/assets/5235c3b9-e997-40d2-992f-b95e882720d5) | `CharacterIconID_ClassUnitIcon(F)_EquippedWeapon`<br> ![feMale Alear](https://github.com/user-attachments/assets/2eb69eda-4a77-439c-822c-1d6748d4aa09) |
</details>

**Icon Weapon** determine which version of the sprite set will show when you access the class change list. If it says "Sword" the sprite shows will have a Sword, etc.

<details><summary><strong>Step Frame</strong> effect unknown but here's generally which class has what in vanilla.</summary>

| Step Frame `8` | Step Frame `14` | Step Frame `19` | Step Frame `20` |
|-|-|-|-|
| DLC Classes, Enemy Monsters & Emblem Classes. | Everything else. | Cavalry | Fliers |
</details></details></details></details></details>

## [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable)
<details>

Things will make more sense if you click the heading above. You may not need to read this section if you used [Unit Asset/Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) to make your character.

[If you want to make a custom model...](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding)

Many of the fields work in multiple or all Modes but in this guide we'll be describing how the general unit has their Asset Table items.

[List of all fields that require strings & what is used ingame.](https://github.com/thane98/Astra/issues/36)

**Comment** doesn't do anything ingame, but setting one would be a good choice anyway to remember what that specific Asset Table item does.

###### Character
<details>You'll need to add at least 3 items if you made a character.

A **Mode** `0` item.<br>
A **Mode** `1` item.<br>
A **Mode** `2` item.

**Mode** `0` affects both **Mode** `1` & **Mode** `2`.
<details><summary>The visual difference between <strong>Mode</strong> <code>1</code> & <strong>Mode</strong> <code>2</code></summary>

| | **Mode** `1` | **Mode** `2` |
|-|--------|--------|
| **女装** | ![oBody female](https://github.com/user-attachments/assets/9806cbc7-9841-414c-aa0f-3669db0f1dc5) | ![uBody female](https://github.com/user-attachments/assets/d65afe77-6c85-4530-ade4-73feea7c847b) |
| **男装** | ![oBody male](https://github.com/user-attachments/assets/bcc144cd-db97-4d6e-aebd-cb1231b61cd8) | ![uBody male](https://github.com/user-attachments/assets/1182eafc-f2fb-4eec-977c-bb5efabe35eb) |

Used [Adjusted Map Zoom and Rotation](https://gamebanana.com/mods/459296) for Mode 1 screenshots.
</details><details><summary>Generally here's what fields each <strong>Mode</strong> edits regarding Characters.</summary>

| **Mode** `0` | **Mode** `1` | **Mode** `2` |
|-|-|-|
| Comment<br>Conditions<br>All of the Colour section except Hair Color, Grad Color & Toon Color.<br>All of the Scale section & Volume section.<br>Voice [(To make your own voice...)](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Voice-SoundBank) | Comment<br>Conditions<br>Head Model<br>Hair Color |Comment<br>Conditions<br>Head Model<br>Hair Model<br>All of Animation except Body Anim. |</details>

For all **Modes**, generally using the **Character - Name** address will suffice.<br>If your character's names address was `MPID_Alear`, that's what you'll use in **Conditions**.</details></details>

###### Items
<details>

If you made a custom model for **Mode** `1`, you need to add an Asset Table item. Same goes for **Mode** `2`.

For all entries here, `IID_NameOfWeapon` is used in  **Conditions**.
<details><summary>Generally here's what fields each <strong>Mode</strong> edits regarding Items.</summary>

| **Mode** `1` | **Mode** `2` |
|-|-|
| Left Hand &/or Right Hand `oWep_...`<br> | Left Hand &/or Right Hand `uWep_...`<br><br><details><summary>If Sword</summary>Accessory 1 Locator `l_swdbox_loc`<br>Accessory 2 Locator `l_swdgrip_loc`<details><summary>Regular Sword</summary>Left/Right Hand `uWep_Sw##-Sw`<br>Accessory 1 Model `uWep_Sw##-Sb`<br>Accessory 2 Model `uWep_Sw##-Gr`</details><details><summary>Engaged Sword</summary>Left/Right Hand `uWep_Sw##` or `uWep_Sw##_`<br>Accessory 1 & 2 Model `null`</details></details><details><summary>If Bow</summary>Left & Right Hand `uWep_Bw##-Bw` & `uWep_Bw##-Ar`<br>Accessory 1 Model `uWep_Bw##-Qv` or `null`<br>Accessory 1 Locator`l_swdbox_loc`</details><details><summary>If Fist, you need two items</summary><details><summary>Item 1</summary>Conditions `IID_NameOfNewWeapon;!情報;`<br>Accessory 1 Model `uWep_Ft##`<br>Accessory 1 Locator `l_swdbox_loc`</details><details><summary>Item 2</summary>Conditions `IID_NameOfNewWeapon;情報;`<br>Left or Right Hand `uWep_Ft##`</details></details><details><summary>(if weapon can attack at range, by itself or through skills) Magic</summary><br>if Physical weapon, name usually starts with `WP_`.<br>if [weapon type](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags) is usually Physical but has [ReverseAttribute Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags) enabled, name usually starts with `MG_Wp`.<br>If Tome, name usually starts with `MG_`.<br>If Cannonball, name usually starts with `MG_Bullet`.<br>If Staff, name usually starts with `RD_`.</details>  |
</details></details>

###### Class
<details>You'll need to add two items if you made a class & if made a new outfit for it.

A **Mode** `1` item<br>
A **Mode** `2` item

For class outfits, you put...

`JID_NameOfClass;男装` in the **Conditions** for guys & girls with Crossdress **Flag** checked.<br>
`JID_NameOfClass;女装` in the **Conditions** for girls & guys with Crossdress **Flag** checked.

<details><summary>Generally here's what fields each <strong>Mode</strong> edits regarding Classes.</summary>

| **Mode** `1` | **Mode** `2` |
|-|-|
| Body Model `oBody...`<br>Body Anim `UAS_..` | Dress Model `uBody...`<br>Body Anim `___#__-#_###__` |
</details>
<details><summary><strong>Mode</strong> <code>1</code> also contains the edits for the Map Scale section.<br>The entries with the following <strong>Conditions</strong> edit <strong>Map Scale Wing</strong> mostly being flying classes. Likely only specific models are affected by <strong>Map Scale Wing</strong> field.</summary>

`JID_ソードペガサス`<br>
`JID_ソードペガサス and AID_異形兵`<br>
`JID_ランスペガサス`<br>
`JID_ランスペガサス and AID_異形兵`<br>
`JID_アクスペガサス`<br>
`JID_アクスペガサス and AID_異形兵`<br>
`JID_グリフォンナイト and 男装`<br>
`JID_グリフォンナイト and 女装`<br>
`JID_ドラゴンナイト and 男装`<br>
`JID_ドラゴンナイト and 女装`<br>
`JID_異形飛竜`<br>
`JID_幻影飛竜`<br>
`JID_異形飛竜 and AID_レア異形兵`<br>
`PID_E006_Boss`<br>
`MPID_Rosado and JID_ドラゴンナイト`<br>
`MPID_Ivy and JID_リンドブルム下級`<br>
`MPID_Ivy and JID_リンドブルム`<br>
`MPID_Ivy and JID_リンドブルム_E`<br>
`MPID_Hortensia and JID_スレイプニル下級`<br>
`MPID_Hortensia and JID_スレイプニル`<br>
`MPID_Hortensia and PID_M014_オルテンシア`<br>
`MPID_Hortensia and JID_スレイプニル_E`<br>
`竜化 and PID_E001_Boss | PID_E006_Hide8`<br>
`PID_M026_ソンブル_竜型`<br>
`MPID_Sepia and JID_メリュジーヌ`<br>
`MPID_Selestia and JID_メリュジーヌ_味方`<br>
`AID_Person_カミラ`<br>
`GID_カミラ | GID_相手カミラ`<br>
`GID_E004_敵カミラ | GID_E006_敵カミラ`<br>
`EID_チキ`<br>
`AID_Person_チキ_竜化 | AID_チキ竜化`</details></details></details>

## Obtaining units
<details>

You obtain units through Lua scripts. You can use the methods listed [here](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.nooy35nbnejn) along with other methods if desired, potentially [custom ones](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-functions) to obtain units.

It can be through [custom Lua scripts that execute when you enter the somniel.](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-scripts-when-entering-Somniel) Example below will have a unit join your party when you complete Chapter 3, only once.
```
function Obtain_Unit_Once()
	    if HubIsCompleteChapter("M003") and VariableGet("G_Obtain_Unit_Once") == 0 then
		VariableEntry("G_Obtain_Unit_Once", 1)
	    UnitJoin("PID_Alear")
	end
end
```
`VariableGet` checks for variable, `VariableEntry` is used for new variables. Both are used so the emblem is only obtained once.
<details><summary>Script names for chapters & link to list of all chapters.</summary>

M000-M026 are internal names for Chapters 0-26.<br>
S001-S015 are internal names for Paralogues 1-15.<br>
G001-G006 are internal names for Divine Paralogues 1-6.<br>
E001-E006 are internal names for Fell Xenologues 1-6.<br>
[Link](https://fireemblemwiki.org/wiki/List_of_chapters_in_Fire_Emblem_Engage) to list of all chapters. 
</details>

You can also obtain units through [chapter scripts,](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting) in the `Script` section.</details>

## Examples
<details>If you've ever stuck, you can always look at these examples.

[Rin - Playable Character (P5X)](https://gamebanana.com/mods/582119) [Oersted's Playable Bosses + NPCs](https://gamebanana.com/mods/424935) [Playable Emblems](https://gamebanana.com/mods/547569) [Astral Paralogues](https://gamebanana.com/wips/92384)</details>