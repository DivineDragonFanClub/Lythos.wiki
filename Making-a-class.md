<details>If this page can be improved, anyone with a Github account can edit any Lythos & Cobalt wiki page!

To add a new class, click `Classes` in the nav bar, then click the top left tiny gray square with dots (`...`), after click `+ Add Item`.

![Add Class](https://github.com/user-attachments/assets/74394723-0aca-4361-ad4b-04a31188a7b0)

Naming it `JID_NameOfClass` (replace `NameOfClass` with actual name of class) is a good choice.</details>

# Fields - Explanations & their functions

###### Top Right Stats
<details>

**Limits** are [class stat caps.](https://serenesforest.net/engage/classes/maximum-stats/) For example, if the HP cap for a class is 50, but the character has an HP limit of 1, the cap for that character in that class would be 51.

[**Bases**](https://serenesforest.net/engage/classes/base-stats/)

**Base Growths** are growths that are only added for units in red & yellow Enemy Team, used to calculate their stats.
<details><summary><strong>Diff Growths</strong> are also only for the same people & are added to <strong>Base Growths.</strong></summary>

**Diff Growths (N)** are applied in Normal difficulty.<br>
**Diff Growths (H)** are applied in Hard difficulty.<br>
**Diff Growths (L)** are applied in Maddening difficulty.</details>

The above & character [growths](https://fengage-calc.vercel.app/) & offsets determine the official join stats of your character. You can download this [spreadsheet](https://docs.google.com/spreadsheets/d/1v7WQyuRc3u4EoYopM2Xx8K0-C_uhWwdNcYMeU9Z5-gI/edit?usp=sharing) to calculate the bases of your unit.</details>

###### Core
<details>

**Name** is the name of your class. All name addresses start as `MJID_` & ends usually in the name of the class.<br>If your class is named `Prince`, naming the address as `MJID_Prince` is a good choice.<br>If unit doesn't have **Characters - Name**, unit will use **Classes - Name** as the **Characters - Name**.

**Help** is the description that shows when you hover over the **Name** of the class. All help addresses start as `MJID_H_` & ends usually in the name of the class.<br>If your class is named `Prince`, naming the address as `MJID_H_Prince` is a good choice.

**Rank** determines if the class is [Base](https://fe17.triangleattack.com/classes#base) or [Advanced](https://fe17.triangleattack.com/classes#advanced). A class set as [Base,](https://fe17.triangleattack.com/classes#base) can be [Special](https://fe17.triangleattack.com/classes#special) depending on the class' **Max Level**. Open `<details>` under **`Stats`** to learn more.<br>The [skill commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) JobRankCommand down to JobRankHighCommand check for this. [Skill Commands Plugin](https://gamebanana.com/mods/574346) affects those particular skill commands.
<details><summary><strong>Style</strong></summary>

Sets the [class type.](https://fe17.triangleattack.com/classes) Some [engage skills](https://fe17.triangleattack.com/skills#engage_skill) & [engage attack skills](https://fe17.triangleattack.com/skills#engage_attack) are affected by class type, which is applied through [Class Skill Attributes](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#class-skill-attributes) fields. The [skill commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) that check for **Style** are CheckClassTypeCommand down to DragonClassTypeCommand.

There are 9 preset **Styles** a class can fall under, but you can add more or remove some.
```
スタイル無し // Civilian class type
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

| `Arc`her | `Arm`or | `B`arbari`an` | `Bra`ve | `Fig`hter | `Lord` | `Mag`e | `Mer`cenary | `Peg`asus `K`night | `Pri`est | `Sold`ier | `So`ldier `K`night | `Thi`ef |
| - | - | - | - | - | - | - | - | - | - | - | - | - |
| Archer | Sword/Lance/Axe Armor | Barbarian | Successur (Base & Advanced)<br>Hero<br>Roy/Leif/Ike/Byleth/Corrin Emblem | Axe Fighter | Dragon Child/Divine Dragon<br>Fell Child<br>Great Fell Dragon (Sombron) | Mage | Sword Fighter | Sword/Lance/Axe Flier | Martial Monk | Lance Fighter | Sword/Lance/Axe Cavalier | Thief |
</details>

**Sort** - Effect of field is shown when you select Inventory, a unit next, then Change Class. This affects where the class is placed in the class change list. The higher the **Sort**, the lower it's placed in the list.
<details><summary><strong>Flag</summary></strong>

**Can Class Change** checks allows character in that class to use items with [UseTypes 23-24 (UseType 25 doesn't do anything) & 40-41.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#itemdata)

**Common Class** checked means anyone can class change into that class. Unchecked means that the unit must join or be in that class tree to be able to reclass to it later if they switch classes after unit joins.

**Female Only** means that characters whose **Gender** is set to Female are the only ones that be in that class. The [Male Locked Classes](https://gamebanana.com/mods/593718) mod allows you to have some classes to only be for Males.

**Can Appear in Encounters** checked means that foes can be in that class in skirmishes.</details>

**Attrs** - If foe has SID which **Skills - [Efficacy - Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums)** matches **Attrs**, foe's weapon might is multiplied by **Skills - [Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) - Value**, which is usually 3. Specific [skill commands,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#skill-commands) UnitAttributeCommand down to MorphAttributeCommand check for it.</details>

###### Stats
<details><details><summary><strong>Move Type</strong></summary>

In Terrain.xml, each Terrain is assigned a `COST`. The game uses that & the **Classes - Move Type** to determine how much move is needed to pass through terrain with that `COST`. [There is a total of 5.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#jobdata)

In Vanilla, every class that walks on foot has **Move Type** `1`.<br>
All cavalry have **Move Type** `2`, all fliers have **Move Type** `3`.

Only a few classes have **Move Type** `4`, those being<br>
Great Fell Dragon, Corrupted & Phantom Wyrm.

No class in vanilla has **Move Type** `5`.

As of writing, if you want to edit how much movement each **Move Type** requires to pass through terrain with specific `COST`, you'll need to edit Terrain.xml with a program like Notepad++. [Issue has already been made.](https://github.com/thane98/Astra/issues/53)

The data will look something like this:
```
			<Param Out="" Name="COST_不可" None="255" Foot="255" Horse="255" Fly="255" Dragon="255" Pad="255" ColorR="5" ColorG="20" ColorB="50" ColorA="225" />
			<Param Out="" Name="COST_空" None="255" Foot="255" Horse="255" Fly="1" Dragon="255" Pad="255" ColorR="25" ColorG="50" ColorB="90" ColorA="200" />
			<Param Out="" Name="COST_平地" None="255" Foot="1" Horse="1" Fly="1" Dragon="1" Pad="255" ColorR="100" ColorG="120" ColorB="150" ColorA="200" />
			<Param Out="" Name="COST_林" None="255" Foot="2" Horse="2" Fly="1" Dragon="1" Pad="255" ColorR="55" ColorG="90" ColorB="130" ColorA="200" />
			<Param Out="" Name="COST_浅瀬" None="255" Foot="3" Horse="3" Fly="1" Dragon="1" Pad="255" ColorR="40" ColorG="70" ColorB="110" ColorA="200" />
			<Param Out="" Name="COST_竜のみ" None="255" Foot="255" Horse="255" Fly="255" Dragon="1" Pad="255" ColorR="100" ColorG="120" ColorB="150" ColorA="200" />
```
</details>

**Max Level** is the level cap. If class is [Base](https://fe17.triangleattack.com/classes#base) **Rank** & **Max Level** is greater than 20, class becomes [Special](https://fe17.triangleattack.com/classes#special) rank.

**Internal Level** from the class is added to the characters own **Internal Level** if reclassed/joined in. **Level** + **Internal Level** = Total Level. The higher the Total Level the lower the exp gain.

**[Advanced Class](https://fe17.triangleattack.com/classes#advanced) 1** & sometimes **[Advanced Class](https://fe17.triangleattack.com/classes#advanced) 2** are set using JIDs for **[Base Classes.](https://fe17.triangleattack.com/classes#base)** When unit joins in **[Base Class](https://fe17.triangleattack.com/classes#base)**, this allows unit to use items like Master Seal to class change to either class if they have the proper [proficiencies.](https://fireemblemwiki.org/wiki/Proficiency) [Link](https://fireemblemwiki.org/wiki/List_of_classes_in_Fire_Emblem_Engage) to class chart that lets you easily see original class tree.
<details><summary>Once you click the link that lets you see the class trees...</summary>

Make sure that you click the white triangles beside `Changes to`, so that it lets look like **Finish**.
| Start | Finish |
|-|-|
| ![Changes to start](https://github.com/user-attachments/assets/40e95a9f-09c1-4359-bfab-ec52525005ce) | ![Changes to finish](https://github.com/user-attachments/assets/066b20f5-4cf2-43bf-b41f-5ae5ae367474) |
</details>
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
| Sets which [proficiencies](https://fireemblemwiki.org/wiki/Proficiency) are required to change into that class except Tool. Even though Astra as of writing lets values be more than 0, 1, 2 or 3, they can only be those values. Those values each do different things.<br><br>0 means you don't need to it change into that class.<br><br>1 means you need that [proficiency](https://fireemblemwiki.org/wiki/Proficiency) to reclass to every weapon combo version that class offers.<br><br>**You can't have a class weapon set to 2 & another class weapon set to 3 at the same time in a class.**<br><br>2's are set to more than one weapon type. Game takes 1 of every weapon into their own seperate reclassable versions.<br><br>List of classes in vanilla that have weapons set to 2:<br>`JID_ブレイブヒーロー // Hero`<br>`JID_ボウナイト // Bow Knight`<br>`JID_ジェネラル // General`<br>`JID_パラディン // Paladin`<br>`JID_ウルフナイト // Wolf Knight`<br>`JID_マージナイト // Mage Knight`<br>`JID_グリフォンナイト // Griffon Knight`<br><br>3's are set to more than one weapon type. Game takes 2 of every weapon into their own seperate reclassable versions.<br><br>List of classes in vanilla that have weapons set to 3:<br>`JID_グレートナイト // Great Knight`<br>`JID_ドラゴンナイト // Wyvern Knight` | These fields set the max weapon level the class can normally wield. If a max weapon level is `_+` that means if unit has a primary [proficiency](https://fireemblemwiki.org/wiki/Proficiency) in that area, the unit will be able to wield weapons a level higher than normal.<br><br>For example, if a class had A+ max weapon level for swords, but a character has a primary [proficiency](https://fireemblemwiki.org/wiki/Proficiency) in swords, they would be able to equip up to S rank swords if changed into that class.|
</details>

###### Skills
<details>

**Skills** - SIDs from the `Skill` section go here. All units in this class will have these skills. It's recommended to have the skills in this section have the Invisible [Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#flag) enabled, read the bottom part of this section to find out why.

**Learned Skill** - SIDs from the `Skill` section go here.<br>If class is [Advanced,](https://fe17.triangleattack.com/classes#advanced) skill will be learned at level 5. If class is [Special,](https://fe17.triangleattack.com/classes#special) skill will be learned at level 25.<br>You can change the learn level with the [Instant Learn Class Skills](https://gamebanana.com/mods/472751) mod.<br>Normally when you learn a class skill, you can't keep it if you reclass, but you can with the [Learn Class Skill Plugin,](https://gamebanana.com/mods/525640) or the [Fates-ish](https://gamebanana.com/mods/648376) mod.

<details><summary><strong>Lunatic Skill</strong> is for red Enemy Team only. This skill will be given in Maddening difficulty but only for enemies who also have the <strong>Lunatic Skill</strong> set in a <strong>Chapter - Dispos</strong>.</summary>

![Classes - Maddening Skill](https://github.com/user-attachments/assets/ec128c67-a47c-412a-bfb9-d1eb41718828)
![Chapters - Dispos - Maddening Skill](https://github.com/user-attachments/assets/f3b63173-b192-4a9a-bac1-6b96c0d4c362)
</details>

It's not recommended to set this for units that are recruitable as the skill icon will disappear but they'll constantly have that skill & it can't be removed when they change to Player Team. You can [code mod](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) to not deal with this restriction.

If you really want to have additional skill icons without having to [code mod,](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) make sure they are [Timing 20.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#timing) Just know they will only show on the top left when hovering over the unit that has them during chapters/skirmishes/Tempest Trials.

</details>

###### Items
<details>

**Class Change Items** is empty for every class. Unknown what it does.

**Unique Items** are the items the class will have in their inventory when starting Fell Xenologue chapters.</details>

###### Visuals
<details>

**AID** stands for Achieve ID. Their names always start as `AID_` & usually ends in the class name. If you want to create a new Achievement condition like defeating a certain number of foes in your new class, you need to [code mod](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) since Achievements are determined by their [Kind.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) It's recommended to give one to your class anyway since all preexisting classes have one.

If you named your class `Prince`, it'd be a good choice to name it `AID_Prince`.
<details><summary><strong>Icon (M)</strong> & <strong>Icon (F)</strong> are used for sprites.</summary>

| Male | Female |
|-|-|
| `CharacterIconID_ClassUnitIcon(M)_EquippedWeapon`<br> ![Male Alear](https://github.com/user-attachments/assets/5235c3b9-e997-40d2-992f-b95e882720d5) | `CharacterIconID_ClassUnitIcon(F)_EquippedWeapon`<br> ![feMale Alear](https://github.com/user-attachments/assets/2eb69eda-4a77-439c-822c-1d6748d4aa09) |
</details>

**Icon Weapon** determine which version of the sprite will show when you access the class change list. If it says "Sword" the sprite shows will have a Sword, etc.

Check the table at the bottom of the [Custom sprites page,](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) it'll help you name your sprites.

<details><summary><strong>Step Frame</strong> effect unknown but here's generally which class has what in vanilla.</summary>

| Step Frame `8` | Step Frame `14` | Step Frame `19` | Step Frame `20` |
|-|-|-|-|
| DLC Classes, Enemy Monsters & Emblem Classes. | Everything else. | Cavalry | Fliers |
</details></details></details></details></details>

## [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable)
<details>

Things will make more sense if you click the heading above. You may not need to read this section if you used [Unit Asset/Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) to make your class outfit.

[If you want to make a custom model...](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding)

Many of the fields work in multiple or all Modes but in this guide we'll be describing how the general class has their Asset Table items.

[List of all fields that require strings & what is used ingame.](https://github.com/thane98/Astra/issues/36)

**Comment** doesn't do anything ingame, but setting one would be a good choice anyway to remember what that specific Asset Table item does. If you're curious on what the preexisting comments mean in English, visit this [page](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) & click `<Details>` under **`The Rest`**.
</details>
<details>
You need to add two items.

A **Mode** `1` item - the model used while `Onmap`,<br>
A **Mode** `2` item - the model used during `Combat`.

<details><summary>The visual difference between a <strong>Mode</strong> <code>1</code> model & <strong>Mode</strong> <code>2</code> a model.</summary>

| | **Mode** `1` - `Onmap` | **Mode** `2` - `Combat` |
|-|--------|--------|
| **女装** | ![oBody female](https://github.com/user-attachments/assets/9806cbc7-9841-414c-aa0f-3669db0f1dc5) | ![uBody female](https://github.com/user-attachments/assets/d65afe77-6c85-4530-ade4-73feea7c847b) |
| **男装** | ![oBody male](https://github.com/user-attachments/assets/bcc144cd-db97-4d6e-aebd-cb1231b61cd8) | ![uBody male](https://github.com/user-attachments/assets/1182eafc-f2fb-4eec-977c-bb5efabe35eb) |
</details>

For class outfits, you put...<br>
`JID_NameOfClass;女装` in the **Conditions** for girls & guys with Crossdress **Flag** checked. If you don't know what that **Flag** does, [click & CTRL+F `Crossdress`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character)<br>
`JID_NameOfClass;男装` in the **Conditions** for guys & girls with Crossdress **Flag** checked.
<details><summary>Generally here's what fields each <strong>Mode</strong> edits regarding Classes.</summary>

| **Mode** `1` | **Mode** `2` |
|-|-|
| Body Model `oBody...`<br>Body Anim `UAS_..` | Dress Model `uBody...`<br>Body Anim `___#__-#_###__` |
</details>
<details><summary><strong>Mode</strong> <code>1</code> also contains the edits for the Map Scale section.<br>The edits of <strong>Map Scale Wing</strong> only apply to models that have wings. Here are the following entries which edit this field in vanilla:</summary>

```
Conditions="JID_ソードペガサス;" BodyModel="oBody_Wng0EF_c000"
Conditions="JID_ソードペガサス;AID_異形兵;" BodyModel="oBody_Wng0EF_c703"
Conditions="JID_ランスペガサス;" BodyModel="oBody_Wng0EF_c000"
Conditions="JID_ランスペガサス;AID_異形兵;" BodyModel="oBody_Wng0EF_c703"
Conditions="JID_アクスペガサス;" BodyModel="oBody_Wng0EF_c000"
Conditions="JID_アクスペガサス;AID_異形兵;"BodyModel="oBody_Wng0EF_c703"
Conditions="JID_グリフォンナイト;男装;" BodyModel="oBody_Wng1FM_c000"
Conditions="JID_グリフォンナイト;女装;" BodyModel="oBody_Wng1FF_c000"
Conditions="JID_ドラゴンナイト;男装;" BodyModel="oBody_Wng2DM_c000"
Conditions="JID_ドラゴンナイト;女装;" BodyModel="oBody_Wng2DF_c000"
Conditions="JID_異形飛竜;" BodyModel="oBody_Fyd0DT_c707"
Conditions="JID_幻影飛竜;" BodyModel="oBody_Fyd0DT_c715"
Conditions="JID_異形飛竜;AID_レア異形兵;" BodyModel="oBody_Fyd0DT_c750"
Conditions="PID_E006_Boss;" BodyModel="oBody_Sds1AT_c049"
Conditions="MPID_Rosado;JID_ドラゴンナイト;" BodyModel="oBody_Wng2DF_c303"
Conditions="MPID_Ivy;JID_リンドブルム下級;" BodyModel="oBody_Lnd0DF_c350"
Conditions="MPID_Ivy;JID_リンドブルム;" BodyModel="oBody_Lnd1DF_c350"
Conditions="MPID_Ivy;JID_リンドブルム_E;" BodyModel="oBody_Lnd0DF_c350"
Conditions="MPID_Hortensia;JID_スレイプニル下級;" BodyModel="oBody_Slp0EF_c351"
Conditions="MPID_Hortensia;JID_スレイプニル;" BodyModel="oBody_Slp1EF_c351"
Conditions="MPID_Hortensia;PID_M014_オルテンシア;" BodyModel="oBody_Slp0EF_c351"
Conditions="MPID_Hortensia;JID_スレイプニル_E;" BodyModel="oBody_Slp0EF_c351"
Conditions="竜化;PID_E001_Boss | PID_E006_Hide8;" BodyModel="oBody_Tik1AT_c000"
Conditions="PID_M026_ソンブル_竜型;" BodyModel="oBody_Sdk1AT_c504"
Conditions="MPID_Sepia;JID_メリュジーヌ;" BodyModel="oBody_Msn0DF_c553"
Conditions="MPID_Selestia;JID_メリュジーヌ_味方;" BodyModel="oBody_Msn0DF_c553b"
Conditions="AID_Person_カミラ;" BodyModel="oBody_Cmi0DF_c561"
Conditions="GID_カミラ | GID_相手カミラ;" BodyModel="oBody_Cmi0DF_c561"
Conditions="GID_E004_敵カミラ | GID_E006_敵カミラ;" BodyModel="oBody_Cmi0DF_c568"
Conditions="EID_チキ;" BodyModel="oBody_Tik1AT_c000"
Conditions="AID_Person_チキ_竜化 | AID_チキ竜化;" BodyModel="oBody_Tik1AT_c000"
```
</details></details></details></details>

## Examples
If you've ever stuck, you can always look at these examples.

[Fódlan Dancer Class](https://gamebanana.com/mods/592849)

[ArsTheurgia's Class Pack Version 2](https://gamebanana.com/mods/476783)

[Legacy Class Pack](https://gamebanana.com/mods/603595)

[Playable Emblems](https://gamebanana.com/mods/547569)

[Sorcerer Class and Dark Magic](https://gamebanana.com/mods/651652)

[Bride/Groom Class](https://gamebanana.com/mods/649084)

[Dark Falcon Class](https://gamebanana.com/mods/576001)

[New Shrine Maiden Class for Etie](https://gamebanana.com/mods/497262)

[Astral Paralogues](https://gamebanana.com/wips/92384)