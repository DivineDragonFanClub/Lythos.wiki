> [!NOTE]
>
> <u>**NEXT REVISION HOPEFULLY COMING SOON!**</u>
>
> Info in any Lythos or [Cobalt Wiki](https://github.com/Raytwo/Cobalt/wiki) page may be unnecessary, disorganized, outdated, inaccurate, missing, etc, so we highly encourage you to edit pages to improve them! Anyone with a Github account can edit any page!
> 
> Assume everything is straight from the game unless stated otherwise & if there are any restrictions, you can [code mod](https://divinedragonfanclub.github.io/plugin_hub/introduction.html) your way out of them.
>
> This guide explains how to make a character using [Astra,](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra) [Unity](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) & Lua scripts.
>
> There is some gamedata you may not be able to edit with Astra. If you find you can't edit some gamedata & someone hasn't made an issue already, please make one [here.](https://github.com/thane98/Astra/issues) You can use this [linked tool](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools#assetstudiogui) to extract files. Or you could edit the XML files after making an edit in Astra & saving, then use a text editor like [Notepad++](https://notepad-plus-plus.org/) in both cases.
>
> While testing your Astra/XML/TXT edits & your game is running, please use the [Cobalt reload feature!](https://github.com/Raytwo/Cobalt/wiki/Game-data-&-message-reload) It's a huge time save!

[Lip sync,](https://github.com/DivineDragonFanClub/Lythos/wiki/Fixing-Lip-Sync-Animations-for-uHeads) [sound banks,](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Voice-SoundBank) [Support conversations,](https://github.com/DivineDragonFanClub/Lythos/wiki/Puppet-Files-(Cutscenes)) weren't covered.<br>
Likely will be at a later date.

Please do the following to make sure your character is compatible with the highly popular [Draconic Vibe Crystal: Runtime Randomizer + More mod.](https://gamebanana.com/mods/502630)

Make sure your character is in a [valid class.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class)<br>
Make sure your character has Reliance data.

If a lot of the custom characters you're making are joining the player team party, you'll likely need the [Unit Expansion Plugin.](https://gamebanana.com/mods/513305) 

# [Cobalt Config](https://github.com/Raytwo/Cobalt/wiki/Mods#configuration-file)

# Characters

Click `Characters` in the nav bar, then click the top left tiny gray square with dots (`...`), after click `✚ Add Item`.

![Characters](https://github.com/user-attachments/assets/b93f99c5-7c73-423b-89b2-13041abd6a65)

Naming it `PID_NameOfNewUnit` (replace `NameOfNewUnit` with actual name) is a good choice.

The emblem section is explained in the [Making an emblem guide.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#characters)

Now to explain the fields.

###### Top Right Stats

**Offsets** are basically join stats modifiers. N stands for Normal, H stands for Hard, & L stands for Lunatic, which is named Maddening ingame.

**Limits** are [class stat cap modifiers.](https://serenesforest.net/engage/characters/maximum-stats/) For example, if the HP cap for a class is 50, but the character has an HP limit of 1, the cap for that character would be 51.

The above & the personal/class [growths](https://fengage-calc.vercel.app/) & [class bases](https://serenesforest.net/engage/classes/base-stats/) determine the official join stats of your character. You can download this [spreadsheet](https://docs.google.com/spreadsheets/d/1v7WQyuRc3u4EoYopM2Xx8K0-C_uhWwdNcYMeU9Z5-gI/edit?usp=sharing) to calculate the bases of your unit.

###### Core

> [!IMPORTANT]
> All text requires labels for the text to show ingame.
>
> You should read the `Warning` [here](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging#how-to) before you make your text labels.

**Name** is the name of your character. All name labels start as `MPID_` & ends usually in the name of the character.<br>If your character is named `Jo`, naming the label as `MPID_Jo` is a good choice.<br>If unit doesn't have **Characters - Name**, unit will use **Classes - Name**.

> [!IMPORTANT] 
>
> Your character's [Bond LEVEL UP! Image's (try having the x value be 0.5 first)](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#bond-level-up-image) file name must match the text of the name label after `MPID_`.<br>
> If the file's name is `Jo`, their name label in `Astra - Characters` should be `MPID_Jo`.
>
> As of writing, the Divine Dragon template can't make [Bond LEVEL UP! Image's](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#bond-level-up-image) that properly replace those for pre-existing characters, so only make these images for new characters.

**Help** is the description that shows when you hover over the **Name** of the character. All help labels start as `MPID_H_` & ends usually in the name of the character.<br>If your character is named `Jo`, naming the label as `MPID_H_Jo` is a good choice.

**FID** stands for Face ID. It's used in the faces that appear in the bottom of the screen when there's dialogue. [Like the video here.](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging#unity-textmeshpro) This is the reason why the game doesn’t use the dragon model when you level up & attack as a dragon in the battle. It shares same string as the PID.

**AID** starts as `AID_`, stands for Asset ID.<br>This is just another field that an entry in the Asset Table can check. It can be used for applying specific effects across a wider range, like coloring the skin color of all Corrupted with just one entry.<br>It ends usually in the name of the character.<br>If your character is named `Jo`, naming the label as `AID_Jo` is a good choice.

**Icon ID** is used for sprites.

| Male | Female |
|-|-|
| `CharacterIconID_ClassUnitIcon(M)_EquippedWeapon`<br> ![Male Alear](https://github.com/user-attachments/assets/5235c3b9-e997-40d2-992f-b95e882720d5) | `CharacterIconID_ClassUnitIcon(F)_EquippedWeapon`<br> ![feMale Alear](https://github.com/user-attachments/assets/2eb69eda-4a77-439c-822c-1d6748d4aa09) |

**Army** name always starts as `BID_`. [Achieve.xml](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) searches for it to track how many units are defeated until you can officially receive the bond fragments.

The **Class** set here is the class the unit will join in. [Advanced **Class**es](https://fe17.triangleattack.com/classes#advanced) **Internal Levels** are set to 0 but can be [changed.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#optional) **Class**' **Internal Level** will be added to character's **Internal Level** if character's **Internal Level** is 0. More on **Internal Level** later.<br>[If you'd like to make a class for your character.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class)

**Gender**, **Nation**, & **Age** affect [cooking.](https://serenesforest.net/engage/somniel/cafe-terrace/dish-titles/)<br>Only [5 skills](https://serenesforest.net/engage/miscellaneous/skills/#personal) in vanilla [check](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) for gender, those being Fairy-Tale Folk, Admiration, Knightly Escort, Stunning Smile & Disarming Sigh.<br>If you have [Skill Commands Plugin](https://gamebanana.com/mods/574346) installed, you can check for a unit's **Nation**.

[**Birthday**](https://fireemblemwiki.org/wiki/Birthday#Fire_Emblem_Engage) only affects gift giving.

**Flags**

| Actual Astra Preview (as of writing) | Edit |
|-|-|
| ![Character Flags - Astra Preview](https://github.com/user-attachments/assets/231e78c0-76f2-4301-b94f-0b813986fef2) | ![Character Flags - Astra Preview - Screenshot Edit](https://github.com/user-attachments/assets/58f3550b-b4cd-47a3-80c0-dda99ceb5246) |
 
**Playable** must be checked for units that can be recruited to Player Team. Otherwise unit won't show up when they join Player Team.

**BelongName** is unused & effect unknown. Related to **Army**?

**Talent** is unused & effect unknown.

**IgnoreJobSkillRemove** is only set to one character in vanilla, `PID_E003_異形兵強_マージカノン`. Effect unknown.

**DarkWarp** is set for Chapter 26 enemies, Divine Paralogue enemies, Fell Xenologue 3, 5 & 6 enemies. If unit is hit by any [transport staff,](https://fireemblemwiki.org/wiki/Staff#Transport_staves) this happens **(turn sound on!):**

https://github.com/user-attachments/assets/014b00d6-4463-4f24-ae13-a08f03e1ff45

**CrossDress** is set to all versions of Rosado. Character wears the clothes of the opposite gender instead.

**Corrupted Emblem** isn't actually Corrupted Emblem. It makes the character info on map UI is hidden, used for Chapter 22 Emblems.

**Alear Copy?** isn't actually Alear Copy. It allows the character to use the name the player put for Alear, used for Chapter 0 & Chapter 24 Alear.

**SummonWarp** is set for no one. If unit is hit by any [transport staff,](https://fireemblemwiki.org/wiki/Staff#Transport_staves) this happens **(turn sound on!):**

https://github.com/user-attachments/assets/1ad5fb02-d822-4186-bcb5-9245d27f0b1e

If unit also has **Dark Warp** checked, **Dark Warp** map animation will play instead.

Used attached zip from the top of [this page](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item) to make the videos in this section.

###### Stats

**Level** & **SP** set here is what the unit will join with. **Level** + **Internal Level** = Total Level. The higher the Total Level the lower the exp gain.
Primary Weapons & Secondary Weapons determine the unit's proficiencies, which is used for reclassing.

[Link](https://fireemblemwiki.org/wiki/Proficiency) to more info regarding proficiencies.<br>
Primary = blue & innate. Secondary = white & usually gained through emblems.<br>
Don't check the same weapon type for both Primary & Secondary Weapons, it's unnecessary.

![Profs](https://github.com/user-attachments/assets/8240f996-b284-4dba-b91c-b4f7d54b7ff4)

If both values are 0, the character's proficiencies will be based on their **Inventory**.

**Auto Grow Offsets** are only applied to bases of units that have their **Asset Force** set to 1. More on that later.

![Auto Grow Offsets](https://github.com/user-attachments/assets/dbd3ce9e-3a96-4f93-b5cb-ee2ee260e3ca)

This is an edit, actual values within gray squares are integers.

**Attrs** - If foe has SID which **Skills - [Efficacy - Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums)** matches **Attrs**, foe's weapon might is multiplied by **Skills - [Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) - Value**, which is usually 3. Specific [skill commands,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) UnitAttributeCommand down to MorphAttributeCommand check for it.

###### Skills

**Common** are skills unit will have in all difficulties. <br>**Normal** are skills unit will have in Normal difficulty.<br>**Hard** are skills unit will have in Hard difficulty.<br>**Lunatic** are skills unit will have in Maddening difficulty.

If unit has multiple SIDs, personal skill that has visible [IconLabel](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#iconlabel) must always be on top so it shows in the ingame UI.<br>If unit has SIDs in `Common`, having it set in other sections isn't needed, it's just for the picture.

![Skills](https://github.com/user-attachments/assets/4bca13e9-2749-47a4-87b2-a616bbca87ee)

To make a [personal item](https://fireemblemwiki.org/wiki/Personal_weapons#Engage) for your character, assign them a dummy skill, then have that [item's EquipCondition be that dummy skill.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data)

###### Items

**Drop Item** likely drops items but how is unknown. Does it even work ingame?<br>**Drop Ratio** is the chance to drop the item out of 100.

The items within **Inventory** is what the unit will have when they appear in a chapter or join. If a unit has items in a chapter but it doesn't show in the **Characters - Inventory** section, it's because they have items set in their **Chapter - Dispos** & vice versa.

###### Misc.

**Die** is set for the Fell Xenologue versions of Nel, Zelestia, Gregory & Madeline.

**Support Category** is the [support bonus group](https://serenesforest.net/engage/characters/support-bonus/) the unit falls under. Select **Reliance** in the navbar to edit supports bonuses & support exp. [You can also edit supports with a custom file,](https://github.com/Raytwo/Cobalt/wiki/Additional-supports) [as of writing not with Astra.](https://github.com/thane98/Astra/issues/37)

**Combat Music** is the track that plays when unit enters combat. If the unit doesn't get back into combat for 2 turns, the background music reverts back to how it was before.<br>[Link](https://github.com/bnnm/wwiser-utils/blob/master/wwnames/Fire%20Emblem%20Engage%20(Switch).txt) to titles of sound that can be put here. Likely not all of them will work.<br>[To make your own background music...](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-BGM-SoundBank)

**Exist** only applies in Classic mode.

**Exist Die Chapter** is set for Clanne, Framme, Celine, Alcryst, Fogado, Hortensia, Mauvier. Also set for `PID_M021_異形兵_マージナイト` but may have been an accident by the game devs?

**Exist Die Timing** - If at least 1 & unit dies during a [main chapter,](https://fe17.triangleattack.com/chapters) allows unit to be present in post battle exploration & in the Somniel forever. If they die outside a main chapter, they're gone forever.<br>When unit's HP turns to 0 during battle outside of Arena, unit will be forced to play the **Idle Dying** Anim instead of the **Die B/L/R** anim, defined in the `Anim Set` section.<br>**Die B/L/R** anim will play when chapter in field has been reached.

`1 - Begin` means **Die B/L/R** anim will play instead of **Idle Dying** during chapter in field & after its been completed.<br>
`2 - End` means **Die B/L/R** anim will play instead of **Idle Dying** when chapter in field has been completed.<br>
`3 - Chapter` effect unknown. Does it even do anything?<br>
`4 - Eternal` means **Idle Dying** anim will always play.

This is who has what **Exist Die Timing** & **Chapter** in vanilla.

| `0 - None` | `1 - Begin` | `2 - End` | `3 - Chapter` | `4 - Eternal` |
|-|-|-|-|-|
| Everyone else.<br>`PID_M021_異形兵_マージナイト` `CID_0` | Hortensia - Chapter 16<br>Mauvier - Chapter 22 | Clanne & Framme - Chapter 3<br>Céline - Chapter 5<br>Alcryst - Chapter 11<br>Fogado - Chapter 13 | No one. | Vander<br>Alfred<br>Diamant<br>Ivy<br>Timerra<br>Veyle  |

In Casual/[Phoenix mode,](https://github.com/Raytwo/Cobalt/wiki/New-game-settings#mode) when a `Character` is defeated in battle, the `MID_DIE_CASUAL_NameOfCharacter` text will always play.<br>In Classic mode, if **Exist** is active for a `Character` & if they have it, when they are defeated in battle, the `MID_DIE_EXIST_NameOfCharacter` text will play instead of the `MID_DIE_NameOfCharacter` text.

Used [stat editor plugin](https://gamebanana.com/mods/525671) to make the below gifs.

| Classic mode - Exist Active | Classic mode - Exist Inactive |
|-|-|
| <img src="https://github.com/user-attachments/assets/52dcf460-cf1c-48f5-8472-467b0b0c37c3" /> | <img src="https://github.com/user-attachments/assets/92301461-84ad-47b0-a1da-9dd9f0c2349c" /> |

Does **Talk Pause... Speed/Min Delay/Max Delay** affect the amount of time a piece of dialogue stays when the `Conversation Advancement` setting is set to `Automatic`? It's hard to tell considering the `個人` sheet within Person.xml says that the data type for these fields are [f32,](https://rust.docs.kernel.org/core/primitive.f32.html) but can only increase/decrease by 0.1 and...

**Speed** min/max is 0.8/1.2

**Min Delay** & **Max Delay** min/max is 0/1.

**BMap Size** times itself is how many tiles unit takes up in map. If **BMap Size** greater than 1, unit is immune to movement based skills/staves as if it has the [Immovable Badstate](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate) & terrain bonuses/penalties. 

**No Level Up Dialogue** is set for the following units:

`PID_M010_異形兵_モリオン`<br>
`PID_M014_オルテンシア`<br>
`PID_M017_異形兵_ハイアシンス`<br>
`PID_M023_セピア`<br>
`PID_M023_グリ`<br>
`PID_M024_リュール`<br>
`PID_M025_ルミエル`

Prevents the level dialogue from showing up for people fighting against unit using PIDs.

It's unknown what **Asset Force** actually does other than enable **Auto Grow Offsets** if set to 1.

0 is set for units that can be recruited into Player Team.<br>1 is set for red Enemy Team units.<br>2 is set for Ally Team, yellow Enemy Team & Animals that can stay in the Somniel.

## [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable)

Things will make more sense if you click the heading above. Using [Unit Asset/Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) can make assigning your character's appearance easier.

[If you want to make a custom model...](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding)

Many of the fields work in multiple or all Modes but in this guide we'll be describing how the general class has their Asset Table items.

[List of all fields that require strings & what is used ingame.](https://github.com/thane98/Astra/issues/36)

**Comment** doesn't do anything ingame, but setting one would be a good choice anyway to remember what that specific Asset Table item does.

***

You'll need to add at least 3 items if you made a character.

A **Mode** `0` item - affects both **Mode** `1` & **Mode** `2`.<br>
A **Mode** `1` item - the model used while `Onmap`,<br>
A **Mode** `2` item - the model used during `Combat`.

The visual difference between a **Mode** `1` model & **Mode** `2` model:

| | **Mode** `1` - `Onmap` | **Mode** `2` - `Combat` |
|-|-|-|
| **女装** | ![oBody female](https://github.com/user-attachments/assets/9806cbc7-9841-414c-aa0f-3669db0f1dc5) | ![uBody female](https://github.com/user-attachments/assets/d65afe77-6c85-4530-ade4-73feea7c847b) |
| **男装** | ![oBody male](https://github.com/user-attachments/assets/bcc144cd-db97-4d6e-aebd-cb1231b61cd8) | ![uBody male](https://github.com/user-attachments/assets/1182eafc-f2fb-4eec-977c-bb5efabe35eb) |

Used [Adjusted Map Zoom and Rotation](https://gamebanana.com/mods/459296) for **Mode** `1` screenshots.
Generally here's what fields each **Mode** edits regarding `Characters`.

| **Mode** `0` | **Mode** `1` | **Mode** `2` |
|-|-|-|
| Comment<br>Conditions<br>All of the Colour section except Hair Color, Grad Color & Toon Color.<br>All of the Scale section & Volume section.<br>Voice [(To make your own voice...)](https://github.com/DivineDragonFanClub/Lythos/wiki/Creating-a-Voice-SoundBank) | Comment<br>Conditions<br>Head Model<br>Hair Color |Comment<br>Conditions<br>Head Model<br>Hair Model<br>All of Animation except Body Anim. |

For all **Modes**, you can use one of three `Conditions`, pick which one best fits your needs.<br>
The name label, example, `MPID_Jo`<br>
The asset label, example, `AID_Jo`<br>
The Person ID, example, `PID_Jo`.<br>

## Cook

> [!NOTE]
>
> You need at least four units in the Absent Force to be able to cook at the Cafe Terrace. One of those units are the chef, while another one has to have [`SID_主人公`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills)
>
> Absent Force basically means unit is currently in party but not currently in map. That means everyone in the Somniel is in the Absent Force.
>
> If unit has a pending support with the character that has [[`SID_主人公`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) in vanilla this is Alear,] they can't appear as a chef.

To make cooking data for your character, in the navbar, click `Cook`, click `Main`, then click the top left tiny gray square with dots (`...`), after click `✚ Add Item`.

<img src="https://github.com/user-attachments/assets/c4bbc3af-f425-4c35-92f7-7931da1e8222" />

The below information will make more sense on Serenes Forest pages.

[**Taste 1 & 2** = `Character-specific (SS~G) [slot 1 & 2]`,<br>
**Taste 3** = `Character-specific (SS~G) [slot 3]`](https://serenesforest.net/engage/somniel/cafe-terrace/dish-titles/)

[**Very Good Food** = `Expert`<br>
**Good Food** = `Skilled`<br>
**Have Cooked Food** = `Capable`<br>
**Challenging Food** = `Eager`](https://serenesforest.net/engage/somniel/cafe-terrace/cooks-titles/)

[What **Liked & Disliked Foods** specifically do...](https://serenesforest.net/engage/somniel/cafe-terrace/favourite-dishes/)

**Bento** - [If the unit cooking achieves a C rank or higher, the player will receive a packed meal, which serves as a consumable that can be eaten for 20 HP.](https://fireemblemwiki.org/wiki/Somniel#Caf%C3%A9_Terrace) [These meals have a Flag set,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) where [if a new meal is cooked before the old one is eaten, the old one will be discarded.](https://fireemblemwiki.org/wiki/Somniel#Caf%C3%A9_Terrace)

The [Use](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) of Meals is required for [Favorite Food](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) to activate.

You can put any item in this slot, not just Meals, but just like with [obtaining certain items via Fishing...](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#obtaining-items)

Both Mask Colors changes the color of certain things in the Café Terrace, depending on the unit that can be currently selected to Order a Meal. The chef can change by beating a chapter, or going into My Room & sleeping.

**Mask Color 100** changes the color of table cloths, edge of dining table surfaces, some flowers in vases, some of the wooden parts of chairs, & the jukebox.<br>**Mask Color 75** changes the color of specific strips on vases & a specific table.

In the [Photo Shoot+](https://gamebanana.com/mods/653608) taken screenshot, the **Mask Color 100** :green_square: value was set to 255 & the **Mask Color 75** :red_square: value was set to 255.
<img src="https://github.com/user-attachments/assets/24e2c06c-188d-4298-8ead-905acdd90b4f" />

**Se Event** is set for<br>Anna, hers is `SE_Cafe_ANNA_01` &<br>Lindon, his is `SE_Cafe_LINDEN_01`.

It's the sound that will play when cooking has started. You can input sound titles in the [list here,](https://github.com/bnnm/wwiser-utils/blob/master/wwnames/Fire%20Emblem%20Engage%20(Switch).txt) but not all of them will work. Putting BGM audio here is not recommended, as it will play on top of the audio track playing in the Somniel & it won't go away unless you've officially entered a stage's map.

## Wake Up Data

## Somniel Dialogue

## Exploration Dialogue

## Obtaining units

You obtain units through Lua scripts. You can use the methods listed [here](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.nooy35nbnejn) along with other methods if desired, potentially [custom ones](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-functions) to obtain units.

It can be through [custom Lua scripts that execute when you enter the somniel.](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-scripts-when-entering-Somniel) Example below will have a unit join your party when you complete Chapter 3, only once.

```
// Lua Script to add "PID_MyCharacter" to the party.
function GetMyCharacter()
// If Chapter 3 is complete (M003) and Unit (PID_MyCharacter) is not in the specific forces below.
   if HubIsCompleteChapter("M003") and UnitGetForce("PID_MyCharacter") != FORCE_ABSENT and UnitGetForce("PID_MyCharacter") != FORCE_DEAD and UnitGetForce("PID_MyCharacter") != FORCE_LOST and UnitGetForce("PID_MyCharacter") != FORCE_EMPTY then 
        // Have your Character join the party.
        UnitJoin("PID_MyCharacter")
   end
end
```

`VariableGet` checks for variable, `VariableEntry` is used for new variables. Both are used so the emblem is only obtained once.
Script names for chapters below:

M stands for Main, M000-M026 are internal names for Chapters 0-26.<br>
S stands for Side, S001-S015 are internal names for Paralogues 1-15.<br>
G stands for God, God is the internal name for Emblems, G001-G006 are internal names for Divine Paralogues 1-6.<br>
E stands for Evil, the internal name for Fell Xenologue, E001-E006 are internal names for Fell Xenologues 1-6.

[Link](https://fireemblemwiki.org/wiki/List_of_chapters_in_Fire_Emblem_Engage) to list of all chapters. 

You can also obtain units through [chapter scripts,](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting) in the `Scripts` section.

## Examples
If you've ever stuck, you can always look at these examples.

[Playable Charlotte](https://gamebanana.com/mods/703785)

[Playable Rhajat & Diviner Class](https://gamebanana.com/mods/711931)

[Playable Selkie (FE Fates)](https://gamebanana.com/mods/678568)

[Rin - Playable Character (P5X)](https://gamebanana.com/mods/582119)

[Oersted's Playable Bosses + NPCs](https://gamebanana.com/mods/424935)

[Playable Emblems](https://gamebanana.com/mods/547569)

[Fate Engage/Night](https://gamebanana.com/mods/711222)

[Astral Paralogues](https://gamebanana.com/mods/654022)

###### Credits
<details>

Ashai, DogeThis, Seikatsu, Sierra, triabolical, [Serenes Forest,](https://serenesforest.net/engage/) [Fire Emblem Wiki](https://fireemblemwiki.org/wiki/Fire_Emblem_Engage) - Info

</details>