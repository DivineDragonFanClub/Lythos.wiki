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

The emblem section is explained in the [Making an emblem guide.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#characters)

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

**Attrs** - If foe has SID which **Skills - [Efficacy - Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums)** matches **Attrs**, foe's weapon might is multiplied by **Skills - [Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) - Value**, which is usually 3. Specific [skill commands,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) UnitAttributeCommand down to MorphAttributeCommand check for it.</details>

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

<details><summary><strong>Talk Pause</strong></summary>

Does this affect the amount of time a piece of dialogue stays when the `Conversation Advancement` setting is set to `Automatic`? It's hard to tell considering the `個人` sheet within Person.xml says that the data type for these fields are [f32,](https://rust.docs.kernel.org/core/primitive.f32.html) but can only increase/decrease by 0.1 and...

**Speed** min/max is 0.8/1.2

**Min Delay** & **Max Delay** min/max is 0/1.</details>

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

[If you'd like to make a class for your character.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class)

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
</details>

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

If you made a custom model for **Mode** `1`, like [Map Weapon Models,](https://www.nexusmods.com/fireemblemengage/mods/28) you need to add an Asset Table item. Same goes for **Mode** `2`.

For all entries here, `IID_NameOfWeapon` is used in  **Conditions**.
<details><summary>Generally here's what fields each <strong>Mode</strong> edits regarding Items.</summary>

| **Mode** `1` | **Mode** `2` |
|-|-|
| Left Hand &/or Right Hand `oWep_...`<br> | Left Hand &/or Right Hand `uWep_...`<br><br><details><summary>If Sword</summary>Accessory 1 Locator `l_swdbox_loc`<br>Accessory 2 Locator `l_swdgrip_loc`<details><summary>Regular Sword</summary>Left/Right Hand `uWep_Sw##-Sw`<br>Accessory 1 Model `uWep_Sw##-Sb`<br>Accessory 2 Model `uWep_Sw##-Gr`</details><details><summary>Engaged Sword</summary>Left/Right Hand `uWep_Sw##` or `uWep_Sw##_`<br>Accessory 1 & 2 Model `null`</details></details><details><summary>If Bow</summary>Left & Right Hand `uWep_Bw##-Bw` & `uWep_Bw##-Ar`<br>Accessory 1 Model `uWep_Bw##-Qv` or `null`<br>Accessory 1 Locator`l_swdbox_loc`</details><details><summary>If Fist, you need two items</summary><details><summary>Item 1</summary>Conditions `IID_NameOfNewWeapon;!情報;`<br>Accessory 1 Model `uWep_Ft##`<br>Accessory 1 Locator `l_swdbox_loc`</details><details><summary>Item 2</summary>Conditions `IID_NameOfNewWeapon;情報;`<br>Left or Right Hand `uWep_Ft##`</details></details><details><summary>(if weapon can attack at range, by itself or through skills) Magic</summary><br>if Physical weapon, name usually starts with `WP_`.<br>if [weapon type](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags) is usually Physical but has [ReverseAttribute Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags) enabled, name usually starts with `MG_Wp`.<br>If Tome, name usually starts with `MG_`.<br>If Cannonball, name usually starts with `MG_Bullet`.<br>If Staff, name usually starts with `RD_`.</details>  |
</details></details></details>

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

<details><summary>Characters</summary>

[Rin - Playable Character (P5X)](https://gamebanana.com/mods/582119) [Oersted's Playable Bosses + NPCs](https://gamebanana.com/mods/424935) [Playable Emblems](https://gamebanana.com/mods/547569) [Astral Paralogues](https://gamebanana.com/wips/92384)</details>

<details><summary>Personal weapons</summary>

[Mysterious Merchant's Bow](https://gamebanana.com/mods/617833) [Unique Personal Retainer Weapons](gamebanana.com/mods/551545) [Rin - Playable Character (P5X)](https://gamebanana.com/mods/582119) [Playable Emblems](https://gamebanana.com/mods/547569)</details></details>