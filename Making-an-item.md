> [!NOTE]
> We highly encourage you to edit any Lythos & Cobalt wiki page that could use improvements! [Recall any battle](https://gamebanana.com/tools/19163) & [the attached zip file](https://github.com/user-attachments/files/29813248/All.use_add.type.items.zip) used to create this page, read the config.yaml within the zip to learn more. Assume everything is straight from the game unless stated otherwise & if there are any restrictions, you can [code mod](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) your way out of them. While this guide is made for Astra, there are things you can't edit with it, but you can use this [linked tool,](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools#assetstudiogui) extract the appropriate files & use a XML editor. Or, you could just edit them after making an edit in Astra & saving. While testing your mod, please use the [Cobalt reload gamedata feature!](https://github.com/Raytwo/Cobalt/wiki/Game-data-&-message-reload) It's a huge time save!
<details>

To add a new item, click `Items` in the nav bar, then click the top left tiny gray square with dots (`...`), after click `+ Add Item`.

![Items](https://github.com/user-attachments/assets/9001b20f-e188-475b-a92d-fb6f3b2425c2)

Naming it `IID_NameOfItem` (replace `NameOfItem` with actual name of item) is a good choice.

Now to explain the fields.</details>

###### Top Right Stats
<details>

Both of the below fields effects are applied when you equip or use the item.

**Bonuses** are additional stats. Data type is u8, meaning min is -128, & max is 127. While the additional stat min/max is -20/20, the Bonus min/max being less/more than -20/20 accounts for stat accumulations like -21. Min/max can be lower/bigger with the [Max Stat Caps and Buffs - Cobalt Plugin.](https://gamebanana.com/mods/490747)

**Growth Ratios** add to growth rates. Max 100. Can't be negative. Only active when unit has weapon equipped. Doesn't work with staves. If a weapon is equipped and it's Growth Ratios are affected, those will apply during level up after staff use. [Skill `TotalGrowChange`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#work) doesn't affect this field.

Even though there is a field for Move, the Move stat doesn't get added in when you level up so the Move growth does nothing.

Some of this changes when [Growth Rates Plugin](https://gamebanana.com/mods/685331) is installed. The mod will add growths from all items in inventory, engaged items are included if the unit is engaged, regardless if they're equipped or not. The Movement growth bonus actually works & it does more.</details>

###### Core
<details>

**Name** is the what the weapon will be called. Both fields must have text written in them to apply ingame. Top field is the name address, since all other item name addresses have the `MIID_` prefix, it'd be a good idea to have your item's name address have that prefix. Naming it `MIID_NameOfNewItem` (replace `NameOfNewItem` with actual name) is a good choice. Bottom field is the name ingame.

> **Important**<br>
You may not use [Draconic Vibe Crystal: Runtime Randomizer + More,](https://gamebanana.com/mods/502630) but many, **MANY** others do & they'll likely use your mod with it so pay attention! All items must have name addresses & names! If you don't want a name to appear for your weapon item, give that item the name address `MIID_None`.

**Help** is the text that will display when the item's name is hovered over. Both fields must have text written in them to apply ingame. Top field is the name address, since all other item help addresses have the `MIID_H_` prefix, it'd be a good idea to have your item's help address have that prefix. Naming it `MIID_H_NameOfNewItem` (replace `NameOfNewItem` with actual name) is a good choice.

**Icon** is the name of the sprite that it'll be used for the weapon. You can copy another weapon's **Icon** name to use their sprite, or you can give it a unique name for a new [custom sprite.](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites)

<details><summary><strong><a name="Kinds">Kind</a></strong></summary>

1-8 are self explanatory.

Even if staves have infinite durability, using [Item Surge](https://fireemblemwiki.org/wiki/Enchant) causes them to disappear.

[`9 - Special`](https://serenesforest.net/engage/weapons-items/special-weapons/), is for weapons.

[`10 - Tool`](https://serenesforest.net/engage/weapons-items/items/) are the only items that will show in the convoy section with the bag icon.<br>
`11 - Shield` & `12 - Accessory` maybe were carried over from Shadows of Valentia, but were dummied?

`13 - Precious` is set for only 3 [items:](https://fe17.triangleattack.com/items)<br>Time Crystal<br>Promise Ring<br>Silver Card<br>They enable hardcoded things, but you can change the discount from Silver Card possession with [Bad's Cheat and Quality of Life Plugin.](https://gamebanana.com/mods/502775)

The following are set for 1 item & are used for [forging:](https://serenesforest.net/engage/somniel/forging/)<br>`14 - RefineIron` is set for Iron Ingot.<br>`15 - RefineSteel` is set for Steel Ingot.<br>`16 - RefineSilver` is set for Silver Ingot.

`17 - PieceOfBond` is set for Bond Fragments. You can't obtain bond fragments through purchasing them in the shop.<br>`18 - Gold` is set for currency you can use in the shop. The actual amount gained when you obtain these items is determined by the **Price.** If the price of a **Kind** 17-18 item is 1234567, you'll gain 1234567 bond fragments/gold when you obtain that item.

`19 - Num` likely doesn't do anything. All enums that are named as `Num` were probably used during game development to quickly check how many enums there were for each enum type.</details>

<details><summary><strong><a name="UseTypes">Use Type</a></strong></summary>

Many of the **Use Type** names match the names of [Skill **Bad States**,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing/#badignore--badstate) but those types of staves don't need have the `BadState` within the SID in `GiveSids` to match the **Use Type**. Since in vanilla, the Item **Use Type** matches the **Bad State** within the SID in [**Skills - Give,**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) it's recommended to do the same. Items with those **Use Types** must have at least 1 SID in [**Skills - Give.**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1)

Certain use types won't fully work or work at all if the **Range Target** or **Usable** [**Flag**](#Flags) is enabled. 

Likely **Use Type** `1 - Attack` only works with [**Kinds**](#Kinds) `1-6,8-9`,<br>while the rest of the **Use Types** only work with [**Kinds**](#Kinds) `7` & `10` with the [**Usable** Flag](#Flags) checked off.

If unit has a [Skill with RangeI](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields) 255, the only UseTypes not disabled are:<br>`8 - Rewarp`<br>`16 - Torch`

`1 - Attack` - Item can be attacked with. [When **Use** command](#Flags)/Enchant Surge is selected, item will disappear even if item has 255 uses & will heal HP based on the original might/power of the weapon. If set on staff can only targets allies, but doesn't do anything.

`2 - Heal` - Item can be used to heal HP.

`3 - RestHeal` - Set on Great Sacrifice, Qi Adept bonus staff & Veronica's Engage Fortify. Use to heal HP & cure negative status.

`4 - Revive` - Unused & unknown if there's an effect ingame. If set on staff, must have SID in GiveSids in order to use. Can only target self & allies.

If unit has battled, unit is not able to be targeted by UseType until clears negative status with UseTypes<br>`3 - RestHeal`<br>`18 - Rest`<br>`37 - BlessRest`<br>`39 - BlessRestPlus`?

`5 - Warp` - Set on [Warp.](https://fireemblemwiki.org/wiki/Warp) Can only be used on other units in the same team, won't move self to selected tile if used on self.

`6 - Rescue` - Set on [Rescue.](https://fireemblemwiki.org/wiki/Rescue_(staff)) find out how game determines which tile ally lands on after rescue use.

`7 - EngageAdd` - Set on [Nodus.](https://fireemblemwiki.org/wiki/Nodus) **Power** matches how many Engage meter ticks are added to unit's engage meter.

`8 - Rewarp` - Set on [Rewarp.](https://fireemblemwiki.org/wiki/Rewarp) Only works on self & allies. When **Range Target** [**Flag**](#Flags) is checked, [`RangeExtend`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields) buffs are ignored. If used when [`RangeExtend`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields) is max but unit is too far away from other allies, allies won't be warped. Find out how game determines which tile ally lands on after Rewarp use with Augment.

**UseTypes** 9-14 only work against foes.<br>
`9 - Freeze` - Set on [Freeze.](https://fireemblemwiki.org/wiki/Freeze)

`10 - Sleep` - Not set on any items.

`11 - Silence` - Set on [Silence.](https://fireemblemwiki.org/wiki/Silence_(staff))

`12 - Charm` - Not set on any items.

`13 - Berserk` - Not set on any items.

`14 - Weakness` - Not set on any items.

`15 - Again` - Set on the staff used in [Goddess Dance.](https://fireemblemwiki.org/wiki/Dance_of_the_Goddess) Use to allow allies to act again, like Dance.

`16 - Torch` - Set on [Illume.](https://fireemblemwiki.org/wiki/Torch_(staff)) [**Distance**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) doesn't work work if set to `Tools`. When set on Staff, & [**Range O**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) is at least 1, may be the only **Use Type** that allows unit to be able to target allies & foes. [**Distance**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) can be 0. When **Range Target** [**Flag**](#Flags) is checked, [**Skills - Give**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) doesn't work.

If [**Range O**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) is at least 1, [**Skills - Give**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#skills-1) sometimes doesn't work if targeting self.

`17 - Food` - Not set on any items. When unit is not at MaxHP, unit can use item. Actual effect unknown. Was it orignally for [Favorite Food](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) but then scrapped? When used as Staff and hits self, nothing is added to engage meter.

`18 - Rest` - Set on [Restore.](https://fireemblemwiki.org/wiki/Restore) When used, clears negative status.

`19 - Sight Boost` - Set on the [Torch item.](https://fireemblemwiki.org/wiki/Torch_(item)) [**Distance**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data) doesn't work if set to staves. When set to staff, can't move cursor to target allies, but can still affect allies with the Range Target [**Flag.**](#Flags)

`20 - Weapon Rank Increase` - Not set on any items. Can use item when chapter/skirmish/Tempest Trial officially starts. No actual effect? Scrapped Arms Scroll? When used as Staff and hits self, nothing is added to engage meter.

`21 - Stat Increase` - Set on items that [permanently boost stats](https://fireemblemwiki.org/wiki/Item#Permanent_stat-boosting_items) when used like Seraph Robe. Bonus field can be negative or postive or negative integer.

For both this and the below **Use Type**, if you [Use](#Flags) the item when the actual chapter/skirmish/trial starts and you're in the map, no matter how many Bonus.Stats are above or below 0, the following pop up will only say one stat is increased/decreased.

When Bonus.Stats are negative integers:

If unit has all basics stats, HP, Mov & Bld capped, unit can't be targeted & can't use item.

When item has Use [**Flag,**](#Flags) and all Bonus.Stats integers are negative or 0, can keep using even if HP is 1 & unit has base class Move.

If user used a stat booster that increased a stat by 127, the unit keeps that amount in their "internal stat bank" even if their actual stat is a class cap below 127. This means that when a stat booster that reduces stats like that are used, the 127 is subtracted and not the actual unit's stat. Unit's stats are actually reduced when this "internal stat bank" is low enough.

`22 - Enhance` - Set on [Tonics.](https://fireemblemwiki.org/wiki/Item#Temporary_stat-boosting_items) There must be at least one Bonus field above 0 for item to work. If item isn't equippable, item must have Use [**Flag,**](#Flags) have at least one Bonus.Stat that is positive, & must be Used in order to apply Bonus field edits. Item can be used before or during chapter/skirmish/Tempest Trial. Boost will be removed after chapter/skirmish & all Tempest Trials.

<details><summary>Does weird things when Staff uses Staff command and Bonus.Hp is an integer above or below 0. Same thing happens when set to <code>21 - Stat Increase</code></summary>

When Bonus.HP is negative and is set on a staff & Staff is used, unit's HP will reduce by the Bonus.HP value times the number of units hit by staff. Unit's HP can't go below 0, if unit has 1 HP, unit's HP will increase by Bonus.HP value before unit hits targets with staff.

https://github.com/user-attachments/assets/80b44104-49c5-4b46-aa37-acf5c4957062

When Bonus.HP is positive and is set on a staff & Staff is used, unit's HP will increase by the Bonus.HP value times the number of units hit by staff. If unit reaches max HP after staff is used on target, green numbers seen when using items like Vulnerary pops up.

https://github.com/user-attachments/assets/1cfcfded-6cf9-4d27-a37d-7585d5245884
</details>

`23 - Master Seal` - Set on [Master Seal.](https://fireemblemwiki.org/wiki/Master_Seal) Allow units in base classes to reclass to advanced classes. Only pre-existing Master Seals can be used.

`24 - Secondary Seal` - Set on [Second Seal.](https://fireemblemwiki.org/wiki/Second_Seal) Allows units to reclass to base, advanced or special classes. Only pre-existing Second Seals can be used.

`25 - CCExtra` - Not set on any items. No effect ingame? Like `23-24`, item with these **Use Types** are stored in the Somniel storehouse instead of the Convoy where regular items are stored. 

`26 - Creation` - Set on [Obstruct.](https://fireemblemwiki.org/wiki/Obstruct_(staff)) When Range Target [**Flag**](#Flags) is checked, [`RangeExtend`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields) buffs are ignored. Can use on self tile, but won't do anything there.

When [`RangeExtend`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields) is an integer like 99, the game will allow up to 128 Obstruct blocks to be placed. Once there is 128 Obstruct blocks, unit can't use item.

Prioritize placing Obstruct blocks in the following order:
1. Putting Obstruct blocks in removable terrain that overlaps on base terrain.
2. Top left corner, left to right.
3. Next row below, left to right.
<details><summary>Video</summary>

https://github.com/user-attachments/assets/c5eea0a7-7fe3-4fe8-95f3-22e2d4224473
</details>

`27 - Draw` - Set on [Entrap.](https://fireemblemwiki.org/wiki/Entrap) Can only be used against foes.

`28 - GainExp` - Not set on any items, but is implemented! Staves can't use this to give EXP to allies.

`29 - Stun` - Set on [Fracture.](https://fireemblemwiki.org/wiki/Fracture) Only works against foes.

`30 - Detox` - Set on [Antitoxin.](https://fireemblemwiki.org/wiki/Antitoxin) Use to cure poison status & heal HP.

`31 - GiveSkill` is set for Holy Water & Reflect. When item is used, skill will be given to target. If unit already has the SID written here & the [Life](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#life) of the SID ingame is the same as what is written in the `Skill` section, unit can't use item until [Life](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#life) has changed. This is the only **Use Type** that can give skills for items with Kind `10 - Tool`?

`32 - Foodstuff` - Set on [Food Ingredients.](https://fe17.triangleattack.com/items) Can be used to [feed Sommie](https://serenesforest.net/engage/somniel/sommie/) & for [cooking.](https://serenesforest.net/engage/somniel/cafe-terrace/dishes/)
<details><summary>If you want Sommie to be able to eat your item,</summary>

click Mascot in the navbar, next select Food, then select `...` near the top left, finally click Add Item.<img src="https://github.com/user-attachments/assets/ec491e24-889e-440f-86f8-8fa3ba26aab0" /></details>
<details><summary>If you want to add the food to a dish, or someone liked/disliked foods, etc,</summary>

click Cook in the navbar, then go from there. <img src="https://github.com/user-attachments/assets/bdefb48f-f1c6-48d9-a1c0-9134067fdc26" /></details>

`33 - Gift` - Set on [Gifts.](https://fireemblemwiki.org/wiki/Gift#Fire_Emblem_Engage) Unit with [`SID_主人公`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) can give these items to allies to gain support points with them.

`34 - Material` - Set on [Materials,](https://fe17.triangleattack.com/items) that aren't ingots. Used to [augment engage weapons,](https://serenesforest.net/engage/somniel/augmenting-engage-weapons/) but can only use pre-existing material.

`35 - FishingRod` - Set on fishing rods, these item are used for Somniel [fishing](https://serenesforest.net/engage/somniel/fishing/) mini game. Can only use the pre-existing rods for fishing?

`36 - Bless` - 36-39 can only be used on self & allies, & all give [Revival Stones](https://fireemblemwiki.org/wiki/Hit_point#Multiple_health_bars) & are set on the staves used when [Divine Blessing](https://fireemblemwiki.org/wiki/Divine_Blessing) is selected. May only work with staves. Only one PLAYER TEAM revival stone can be in the battle field at one time. Can pass around this revival stone when item is used again.

<details><summary>When <a href="https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields"><code>RangeExtend</code></a> is max, the revival stone will be passed on until it officially sticks onto the unit who's at the bottom in the unit list.</summary>

https://github.com/user-attachments/assets/e5d3c34e-50f5-4361-b185-7517f61eed1b
</details>

`37 - BlessRest` - Set on the staff used in Divine Blessing, Qi Adept version. Also clears negative status like `18 - Rest`.

`38 - BlessPlus` - Set on the staff used in Divine Blessing+, **NOT** Qi Adept version. If the ally is engaged, sets their engage turn counter to its maximum. 

If unit used engage attack:

If the ally does not have an Emblem Ring, restores all HP to them. If the ally does have emblem ring, will heal HP based off of Item **Power.** If ally is synced with an Emblem, fills their engage meter by 3. 

`39 - BlessRestPlus` - Set on the staff used in Divine Blessing+, Qi Adept version. Same as 38, but also clears negative status like `18 - Rest`.

`40 - Enchanter Seal` - Set on [Mystic Satchel.](https://fireemblemwiki.org/wiki/Mystic_Satchel) Allows units to reclass to [Enchanter.](https://fireemblemwiki.org/wiki/Enchanter) Only pre-existing Mystic Satchels can be used.

`41 - Cannoneer Seal` - Set on [Mage Cannon.](https://fireemblemwiki.org/wiki/Mage_Cannon) Allows units to reclass to [Mage Cannonner.](https://fireemblemwiki.org/wiki/Mage_Cannoneer) Only pre-existing Mage Cannons can be used.

`42 - GainSkillPoint` - Set on Novice/Adept/Expert Book. Use to gain [SP.](https://fireemblemwiki.org/wiki/Skill_point#In_Engage) Can be used when set on staff but no SP is gained.</details>

**High Rank Item** affects a field in the [`Classes` section, the **Unique Items** field.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#items) If in [`Chapter` - `Core`, the High Rank Item Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) is checked off, the item in [`Classes` **Unique Items**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#items) will change to whatever item is written in `Item` **High Rank Item**.

For example, if a class gets Steel Sword in their Fell Xenologue starting inventory, & if Silver Sword is written in Steel Sword's `Item` **High Rank Item** & [`Chapter` - `Core`, High Rank Item Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) is checked off, their Steel Sword will be a Silver Sword instead.

<details><summary><strong>High Rank Item</strong> is set on the following items:</summary>

Steel Sword's **High Rank Item** is Silver Sword<br>
Steel Lance's **High Rank Item** is Silver Lance<br>
Steel Axe's **High Rank Item** is Silver Axe<br>
Steel Greataxe's **High Rank Item** is Silver Greataxe<br>
Steel Bow's **High Rank Item** is Silver Bow<br>
Steel Dagger's **High Rank Item** is Silver Dagger<br>
Stiletto's **High Rank Item** is Peshkatz<br>
Elfire's **High Rank Item** is Bolganone<br>
Elthunder's **High Rank Item** is Thoron<br>
Elwind's **High Rank Item** is Excalibur<br>
Mend's **High Rank Item** is Recover<br>
Steel-Hand Art's **High Rank Item** is Silver-Spirit Art</details>

There's also **High Rank Items** in the `Arena` section but it's unused.

**Price** is how much gold the item requires to be bought at shops. The sell value is half the **Price** value. Silver Card possession reduces the **Price** of items by 30%, but is hardcoded. Discount can be edited with [Bad's Cheat and Quality of Life Plugin.](https://gamebanana.com/mods/502775) 

<details><summary><strong><a name="Flags">Flags</a></strong></summary>

| | | |
|-|-|-|
| **Rare** is set to [personal weapons,](https://fireemblemwiki.org/wiki/Personal_weapons) S rank weapons & Engage weapons. Prevents you from selling or discarding item. | **Cannot Trade** is set on Engage weapons. Item will not show when Trade command is selected, meaning you can't trade this item. If this item is in convoy, which can happen through [fishing,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#obtaining-items) can't get it out.  | **Usable** enables the Use command to show up when item is inventory. Can only target self. If item also has **Engage** checked off, command will only show when unit is engaged with emblem.<br><br>Can't use items with the following **Use Types:**<br>`9 - Freeze`<br>`10 - Sleep`<br>`11 - Silence`<br>`12 - Charm`<br>`13 - Berserk`<br>`14 - Weakness`<br>`16 - Torch`<br>`26 - Creation`<br>`27 - Draw`<br>`29 - Stun`<br></details><br>Can use items with the following <strong>Use Types</strong> but don't do anything:<br>`4 - Revive`<br>`5 - Warp`<br>`6 - Rescue`<br>`8 - Rewarp`<br>`17 - Food`<br>`20 - WeaponLevelUp` |
| **Chapter Only** is set on the following items:<br><br>Chapter 0 only Liberation<br>Chapter 14 & Leaf paralogue only Fracture<br>Leaf paralogue only Freeze & Silence<br>Chapter 19 only Rescue<br>Chapter 19 & Celica paralogue only Flame Cannon<br><br>Used as a visual indicator within the Item.xml file only? | **Enemy Only** is only set for Meteors, Thoron that emits purple beams, & a version of Excalibur for Griss. Only enemies can use these items. If an item like this is bought at the shop, is in a player team units inventory right before & after chapter, item will disappear. | **Male Only** isn't set for any item. Only characters who's gender are set as `Male` in the `Characters` section can use this weapon. |
| **Female Only** isn't set for any item. Only characters who's gender are set as `Female` in the `Characters` section can use this weapon. | **Engage** is enabled for items that can only be used when unit is engaged with [emblem.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#items) | **Ignore Weapon Level** isn't set to any items. When set, item is able to be used by everyone, regardless of their class' weapon levels. When buying this item from the shop or accessing the convoy with item in inventory, Weapon Level will show as `--`.<br><br>Everywhere else will show the weapon level letter, & some classes don't have [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable) entries where they can fall back to, (but there are always fallback entries when [Unit/Emblem Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) is installed) which is probably why it wasn't set for any items.<br><br> Weapon Level is still intact, meaning it's still checked by [WeaponLevelCommand.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) |
| **Private** is only set on Engage Stock. Only works if item is **Kind** `10 - Item`? These items will not show when in inventory or convoy. These items can't be traded. When player team unit has these items in their inventory attempt to attack or use staff, game softlocks. For every item with this flag in inventory, & player team unit obtains item during battle, an item slot is invisible. If unit has item with this Flag and they're accessing the convoy, the slot with that item will be uninteractable. | **Not Entrust** - If there's an effect, it's unknown at the moment. | **Invert Weapon Triangle** is only set on the [Lancereaver.](https://fireemblemwiki.org/wiki/Lancereaver) It inverts the [weapon interactions](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-interactions) of the item `Kind`. |
| **Download** - Not set on any items. Was this carryover from Fates? Maybe the game was supposed to check for items with this flag, then automatically give them at a certain point, a la [FEH Heroes DLC.](https://serenesforest.net/engage/miscellaneous/fire-emblem-heroes-bonus/) | **Door Key** isn't set on any items. When unit is beside door, unit can select Door command. After Door command is selected, if item has limited durability, item will lose 1 durability. | **Chest Key** is set on no items. Likely intended to open chests at the cost of 1 durability, however it seems to have no effect ingame. Likely scrapped due to everyone being able to open chests without needing keys. |
| **Ai Unequiable** Flag prevents AI units from being able to equip the item normally, but they'll be able to equip it through [Lua script functions like `BattleSetAttack`.](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.jan6tqps939f) It's set on the following final boss weapons: Whirling Death, Howling Beam, Disengage, Fell Beam, Drain Essence & Summon Vortex. | **Reverse Attribute** swaps the default damage type of a weapons **Kind** to the other. Non tomes & staves are defaultly physical, tomes & staves are defaulty magical. | **Lunch Box** is set to [Meals.](https://fireemblemwiki.org/wiki/Meal) All of these items will be discarded if player decides to cook a meal at the Cafe Terrance again. Specific skills like [Seconds?](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#flag) & [Favorite Food](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) can trigger when a meal is consumed. |
| **Simple Help** - Set only on Flame Cannons. If item is weapon & you're viewing Details, none of the combat stats will show, only the item description shows. | **Range Target** is set for Fortify, Nodus, Reflect, Sacrifice & Goddess Dance staves. Allows unit to hit multiple targets when item is used. When enabled for a weapon, can select Weapon command but doesn't do anything.<br><br>Not the same as [`RangeExtend`.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields)<br><br>[Has a notable interaction with custom skills like Staff Chip.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#to-do-listneed-testing)<br><br>When enabled, doesn't work with the following **Use Types:**<br><br>`5 - Warp`<br>`6 - Rescue`<br>`8 - Rewarp` will work on self, but not on other allies.<br>`26 - Creation`<br>`27 - Draw` | **Ignore Combat** - Set for. Devastation. If set to equippable weapon, forces unit to use `Onmap` animations no matter what the animations settings are set to. |
| **Force Combat**  - If set to equippable weapon, forces unit to use `Combat` animations no matter what the animations settings are set to. | **Bless** & **Breath** isn't set on any items. Maybe they were suppose to enable animations like **Dragon** & **Bullet** but it was scrapped.<br><br>Might've been related to Divine Blessing skill but since the Mode 2 - Combat animations are all Engage Attacks & the Mode 1 animations are tied to Effect, this Flag wasn't needed? | **Breath** maybe was to convert Magic fields like `MG_Fire` to `MG_FireBreath` in code, but was scrapped when they decided to put strings like `MG_FireBreath` in the Asset Table. |
| **Dragon** - While you can run [Unit/Emblem Outfit Customizer Plugin](https://gamebanana.com/mods/625108) or [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) to allow units to transform into a **Dragon,** you can use this **Flag** too.<br><br>Allows unit to [transform as a Dragon during battle](https://youtu.be/WYTRDmim3rs) with equipped weapon without needing it to put [`SID_竜石装備`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) in the [**Equip Condition**.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data)<br><br>If you're not running the above plugins, you need [AssetTable](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#AssetTable) entries for animations to work properly. You'll also need Characters entries, girls & guy crossdressers will refer to El's Dragon Form in the Asset Table, while guys & girl crossdressers will refer to Rafal's Dragon Form. Click SID in cell for link to entries in zip file. | **Bullet** allows unit to use [cannonball animations during battle](https://youtu.be/LwbWz3-zLas?t=18) with equipped weapon without needing it to put [`SID_弾丸装備`](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#not-dummy-skills) in the [**Equip Condition**.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#weapon-data)<br><br>You'll still need to either edit or add Asset Table entries to get the proper animations for Cannonball animations. |
</details></details>

###### Weapon Data
<details><details>

<summary><strong>Equip Condition</strong> is set for <a href="https://fireemblemwiki.org/wiki/Personal_weapons#Engage">personal weapons</a> & for <a href="https://serenesforest.net/engage/weapons-items/special-weapons/">dragonstones & cannonballs</a> that don't have the Dragon or Bullet flag checked. SIDs are written here, whoever has the SID means they can use that item.<br><br>The following example assumes you want to make a weapon only a character can wield, but you can do more than that, <a href="https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-class#skills">like allowing only certain classes to be able to use the item,</a> etc.</summary>

###### Skills
First you're going to need to add an SID.

In the navbar, click `Skills`, click the gray square with 3 dots in the top left after, then click `Add Item`.

![Add Skills](https://github.com/user-attachments/assets/0059c4c1-ae66-4711-b416-59083370f519)

Naming the SID `SID_CanEquip_NameOfNewWeapon` (replace `NameOfNewWeapon` with actual name) is a good choice.

After you're done, click `Copy`.

![Click Copy](https://github.com/user-attachments/assets/717cedd5-a7c2-48da-ab09-022e2fbd2742)

###### Characters
Go back to Characters, select your custom unit then paste the SID into field[s] of choice.

![SID to Characters](https://github.com/user-attachments/assets/96b8f2e2-e3e4-40f4-a087-8aca69a952d9)

###### Items
Add another item like you did before.

![Items](https://github.com/user-attachments/assets/9001b20f-e188-475b-a92d-fb6f3b2425c2)

Naming it `IID_NameOfNewWeapon` (replace `NameOfNewWeapon` with actual name) is a good choice.

Inside the **Equip Condition**, put the SID you just made in its field.

![SID to Items](https://github.com/user-attachments/assets/0d97478b-94e4-46b3-8ea1-a6b081c2814a)

Now only units with the specific SID you made can equip the new weapon.

If you'd like to be able to [transform as a Dragon during battle](https://youtu.be/WYTRDmim3rs) with your personal weapon, check the Dragon **Flag**.<br>
If you'd like to have [cannonball animations during battle](https://youtu.be/LwbWz3-zLas?t=18) with your personal weapon, check the Cannonball **Flag**.<br>
If you'd like to have breath animations during battle with your personal weapon, check the Breath **Flag**. [Some of these weapons](https://fe17.triangleattack.com/weapons/other) use breath animations.</details>

[Skill commands](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) check for many of the fields below.

**Weapon Rank** is the rank required to use that item. WeaponLevelCommand checks for this. Remember that when you edit a weapon's rank to higher than their class rank, enemies that only hold this weapon in their inventory, will not do anything, effectively becoming statues. [Here's](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#weapon-level-buffs) a low effort way to fix that.

**Weapon Attr** - The only thing this field does is get checked by AttackAttributeCommand down to DarkAttributeCommand?

[**Uses -**](https://fireemblemwiki.org/wiki/Durability) Setting this to 255 makes the item have infinite durability. Beware that when a weapon has limited durability, rewinding the time crystal to when a unit had that weapon equipped will not revert the durability to how it was before. This means that you can potentially get a weapon with 0 durability, be able to attack with it but not actually do anything during the attack.<br>If weapon can be [forged](https://serenesforest.net/engage/somniel/forging/) to +# versions, uses are replenished.

If weapon has uses & deals [bonus damage](https://fireemblemwiki.org/wiki/Bonus_damage#Engage) to specific units, the UI will have them in the same place. <img src="https://github.com/user-attachments/assets/e8594181-ce61-4362-893c-19f4fd822079" />

[WeaponEnduranceCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) checks for this.

**Distance** is only edited for two items, Warp, Rewarp & Torch.

For the `5 - Warp` & `8 - Rewarp* **Use Type**, it affects how many tiles away unit can warp target away from.

For the `16 - Torch` & `19 - Sight Boost` **Use Type**, it affects how far foggy tiles become visible in [Fog of war.](https://fireemblemwiki.org/wiki/Fog_of_war)

**Arena Rate** is the chance out of 100 what weapon your foe will equip when you do Standards battles in the Arena. It is set on regular items, usually 5 or 10, & doesn't work if set on Emblem solo weapons. If this is set to 0 for all weapons, then Standard Arena fights against Emblems are guranteed.

[**Range(I)** should be smaller than **Range(O)**.](https://fireemblemwiki.org/wiki/Range) If **Range I** is 0, item can affect self.

**Power** - If weapon, it's the [Might.](fireemblemwiki.org/wiki/Might) WeaponAttackCommand checks for this.<br> If item, it's the base of [**UseType**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) units added to target[s] when used.

[**Weight**](https://fireemblemwiki.org/wiki/Weight_(weapon)) WeaponWeightCommand checks for this.

[**Hit**](https://fireemblemwiki.org/wiki/Hit) WeaponHitCommand checks for this.

[**Crit**](https://fireemblemwiki.org/wiki/Critical_rate) WeaponCriticalCommand checks for this.

[**Avoid**](https://fireemblemwiki.org/wiki/Avoid) WeaponAvoidCommand checks for this.

[**Dodge**](https://fireemblemwiki.org/wiki/Dodge) WeaponSecureCommand checks for this.</details></details>

###### Staff Data
<details>

**Type** must be set properly for the AI to be able to use staves with specific **Use Types**, but Player Team units can use any **Use Type** staff no matter the type. It's likely that `0 - N/A` Types can be switched to `1 - Basic` and AI will be able to use them.

There are certain [enemy AI](https://github.com/DivineDragonFanClub/Lythos/wiki/Dispos-Enemy-AI#action-commands) actions that check for staff type:<br>Enemy can perform `RD_Heal` action if they have `2 - Heal` staff.<br>Enemy can peform an action that name starts with `IR_` if they have a `3 - Interference` but only with the **Use Types** in the chart below.

Staffs set with `3 - Interference` means the staff can miss, no matter the **Use Type.** Their toggle range is orange, while the others are green. There's a code mod that changes danger zone colors, [link.](https://discord.com/channels/1081322520516493384/1154934346520739860/1519065332185174066)

| <img src="https://github.com/user-attachments/assets/8df49f14-bfef-44ed-be71-344f77a6bfdd" /> `0 - N/A` <img src="https://github.com/user-attachments/assets/8df49f14-bfef-44ed-be71-344f77a6bfdd" /> | <img src="https://github.com/user-attachments/assets/8df49f14-bfef-44ed-be71-344f77a6bfdd" /> `1 - Basic` <img src="https://github.com/user-attachments/assets/8df49f14-bfef-44ed-be71-344f77a6bfdd" /> | <img src="https://github.com/user-attachments/assets/8df49f14-bfef-44ed-be71-344f77a6bfdd" /> `2 - Heal` <img src="https://github.com/user-attachments/assets/8df49f14-bfef-44ed-be71-344f77a6bfdd" /> | <img src="https://github.com/user-attachments/assets/3673e2dc-7652-4de4-9f64-da3f2bcd6741" /> `3 - Interference` <img src="https://github.com/user-attachments/assets/3673e2dc-7652-4de4-9f64-da3f2bcd6741" /> |
|-|-|-|-|
| The rest of the **Use Types**. |  | `2 - Heal`<br>`3 - RestHeal`* | `9 - Freeze`<br>`10 - Sleep`<br>`11 - Silence`<br>`12 - Charm`<br>`13 - Berserk`<br>`14 - Weakness`<br>`27 - Draw`<br>`29 - Stun` |</details>
|  | [RodTypeBasicCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) checks for this. | [RodTypeHealCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) checks for this. | [RodTypeInterferenceCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) checks for this.|

*The Rest part works with any **Type**, but the Heal part only works if **Type** is 2.

**Exp** is the base exp unit will gain times the amount of targets they hit when they select the Staff command with this Staff. The maximum amount of exp that can be gained from selecting the `Staff` comamnd is 100.

In Calculator.xml, this field is represented as `杖経験値`, which is used in the `杖経験計算` parameter, which translates to Staff Experience calculation.<img src="https://github.com/user-attachments/assets/cbab017e-2bc2-48c4-abdb-0efacac6ad8b" /></details>

###### Skills
<details>

**Equip** skills are active when weapon is equipped.<br>If weapon deals [bonus damage](https://fireemblemwiki.org/wiki/Bonus_damage#Engage) to certain units, it's because there are skills inserted here with specific [Efficacy](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#common-flagsenums) values.<br>In the case of staves, skills are active when Staff command is selected, [but there are rules.](https://github.com/DivineDragonFanClub/Lythos/wiki/Staves)

**Passive** skills are active when item is in a unit's inventory.

**Give** skills are given to targets when item is used or attacked with.

**Add** - Any field label with `Add` in it is strictly for the [Enchant skill.](https://fireemblemwiki.org/wiki/Enchant) These skills are given when Item/Weapon Surge is used. **Add Type** must be 31 in order for Item Surge to actually give skills.</details>

###### Other Effects
<details>The fields in this section are just for the [Enchant skill.](https://fireemblemwiki.org/wiki/Enchant)

**Add Target** has four types:

`0 - None` means item can't be Surged.

`1 - Self` Surge affects self & potentially same team allies depending on **Add Range**.

`2 - Around` Surge effect is only for adjacent same team allies, even if **Add Range** is greater than 1.

`3 - Whole` Surge affects all units on same team. All [Weapon Surge's](https://fireemblemwiki.org/wiki/Enchant#Weapon_Surge) in vanilla have this value.
<br><br><br>
**Add Type** same as **Use Type**. Applied when unit does their Enchanter Surge.

16 & 19 checks for **Distance**.

Can surge with 28 & 42 even if all units within team have reached Level & SP cap. There will be a bottom left pop up for every unit on same team within **Add Range** when Surged.

4-5, 6, 8, 15, 17, 20, 28, 36-39, 42 can be Surged with, but don't do anything. 15 can be Surged with when other allies on the same team finish their action, or always if there is at least 1 Skill in Skills - Add.

9-14, 16, 23-27, 29, 33-35, 40-41 can't be Surged at all.

**Add Power** same as **Power**.

**Add Range** is basically the same thing as **Range**.<br>The "Range I" of this field is always 0.<br>The "Range O" of this field is the **Add Range**.<br>For example, if I had the **Add Range** set as 99, the Range would be 0-99.

**Add Effect** same as **Effect**.

**Add Help** same as **Help**, but you [can't edit the actual help text in Astra as of writing,](https://github.com/thane98/Astra/issues/59) you'll need [manually make it](https://github.com/Raytwo/Cobalt/wiki/MSBT-Merging) with a txt editor.</details>

###### Visuals
<details>

**AID** stands for Asset ID. You can use this as an Asset Table **Condition,** it's better to use it if you're making multiple items & if you want them to have the same appearance, since there's a limit of 2048 unique Asset Table **Conditions,** etc. Or you could just use the IID as the Condition.

<details><summary><strong><a href="https://github.com/DivineDragonFanClub/Lythos/wiki/Effect">Effect</a></strong></summary>

Determines the sound & animation played when Animations are OFF. The [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#asset-table) determines what sound & animation is played when Animations are ON.

**Shoot** - What plays when unit uses item.

**Hit** - What plays when unit hits other.

**Cannon** - What plays when unit uses cannons.</details>

**Attack Motion** plays specific `Onmap` battle animations when set to specific values.

<details><summary>Gifs of some <strong>Attack Motions.</strong> Some <strong>Attack Motions</strong> have the character end in a different pose or animation after action and it stays until the next phase they can act in or until they act again in the same phase. All numbers outside of 1-15 range likely play the same animation. Depending on the <a href="https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable#assettablexml">Asset Table</a> <strong>Body Anim</strong>, you may see different animations than what is shown in the tables. You can try new combinations of <strong>Body Anims</strong> & <strong>Attack Motion</strong> values to see new animations not in these tables.</summary>

| Male Divine Dragon **Body Anim** `UAS_Drg1AM` | | | |
|:-:|:-:|:-:|:-:|
| <img src="https://github.com/user-attachments/assets/36f546a7-9522-4a5d-978c-3c5b994b4691" /><br>`1` | <img src="https://github.com/user-attachments/assets/166e66ff-9800-42b4-b7bf-42d217f6cbaf" /><br>`2` | <img src="https://github.com/user-attachments/assets/0f9eb357-ffac-4019-a450-b38d2b16d36e" /><br>`3` | <img src="https://github.com/user-attachments/assets/c83b5f26-6094-4bac-83a3-f5b4e0462ee1" /><br>`4` |
| <img src="https://github.com/user-attachments/assets/ec597f23-1d6f-4490-9529-fea84c7595cf" /><br>`5` | <img src="https://github.com/user-attachments/assets/7cf8dfa5-12e6-4ce3-9984-eb5cabf172c2" /><br>`6` | `7` same as `6`. | `8` same as `6`. |
| <img src="https://github.com/user-attachments/assets/1cf901a8-31f8-4372-a1e4-498b3f81034d" /><br>`9` | <img src="https://github.com/user-attachments/assets/1fbb4f71-7d1f-4785-89bd-01b60a4027e9" /><br>`10` | <img src="https://github.com/user-attachments/assets/af9e4c57-ccde-4d9b-961d-8d29c126c4e9" /><br>`11` | <img src="https://github.com/user-attachments/assets/5eafe31e-e4a7-48c7-afd0-760144a48675" /><br>`12` |
| `13` same as `12`. | `14` same as `12`. | `15` same as `12`. | <img src="https://github.com/user-attachments/assets/c1aac7a6-9017-46cf-8a8d-1a06f26905cb" /><br>`16` |

Male Mage Cannoneer **Body Anim** `UAS_Mcn3AM`
| **Attack Motion** `0` | **Attack Motion** `7`, set to Cannonballs. |
|:-:|:-:|
| <img src="https://github.com/user-attachments/assets/1fcec78c-a142-4b8d-8972-46c49d3084ec" /> | <img src="https://github.com/user-attachments/assets/01ffbd83-dfcf-4cf6-9daf-ca2a3fd5f831" /> |

Black Dragon **Body Anim** `UAS_Sdk1AT`<br>
White Dragon **Body Anim** `UAS_Sds1AT`
| **Attack Motion** `12` | **Attack Motion** `13` | **Attack Motion** `14` | **Attack Motion** `15` |
|:-:|:-:|:-:|:-:|
| <img src="https://github.com/user-attachments/assets/f58ac666-0d94-4a01-ac3f-b8a8a702986f" /><br>Set for [Disengage.](https://fireemblemwiki.org/wiki/Disengage) | <img src="https://github.com/user-attachments/assets/aad16c96-1198-4df7-b6d9-3caca0313b26" /><br>Set for [Whirling Death](https://fireemblemwiki.org/wiki/Whirling_Death) | <img src="https://github.com/user-attachments/assets/680a1b9a-853a-4f50-a319-e6e07eb16fc2" /><br>Set for [Howling Beam.](https://fireemblemwiki.org/wiki/Howling_Beam) | <img src="https://github.com/user-attachments/assets/061c893d-0881-44b8-9db1-6c58c49966de" /> |
| <img src="https://github.com/user-attachments/assets/9bf5080d-0a99-4929-b360-b538e3fc3365" /><br>Set for [Fell Beam.](https://fireemblemwiki.org/wiki/Fell_Beam) | <img src="https://github.com/user-attachments/assets/b8a4d84f-fa88-468a-9bb0-f116b29328d5" /> | <img src="https://github.com/user-attachments/assets/9c258294-8cb1-4b67-ac67-1a9d46fa4ce4" /> | <img src="https://github.com/user-attachments/assets/3baca452-d98a-4933-a3d8-20615ec0846b" /><br>Set for [Devastation.](https://fireemblemwiki.org/wiki/Devastation) |
</details>

**Overlap Terrain** is empty for every item except [Shine.](https://fe17.triangleattack.com/weapons/tome/shine) Terrain ID's that are affected by [OverlapCanRemoveCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) can be inserted here. Only for weapons that can be used for attacking? After used with no [SIDs active set to Pierce `Target`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#target) terrain will be placed in attacked foe's tile[s].</details>

###### Misc.
<details>

**Out** is empty for item. Effect unknown.

**Tutorial** is set for only 3 items, Obstruct, Master Seal & Silver Card. Tutorials IDs names start with `TID_`. When you obtain an item with this set, the Tutorial set for that item will pop up right after.

If you're making a new Tutorial, make sure to look at the [Engage-Enums-and-XML-Flags](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) page, it'll give a clue of what the enums are for.</details>

### Weapon Interactions
<details>

Each item `Kind` has their own row. If for example, in the Sword row, the checkbox in the Axe column is checked, that means that Swords can break axes in phase sword wielder can initiate in. If foe has `Sid` that has [ignores](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate) Interact, this type of break is disabled.

However, this does not disable breaks from skills. Weapon breaks & skill breaks are different [Bad States.](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate) Stun set in [Bad Ignore](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#badignore--badstate) disables breaks entirely.

Reverse means that the weapon has the [**Invert Weapon Triangle Flag**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) enabled. The [WeaponInteractCommand down to BadCommand](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) checks for weapon interactions.</details>

### Forge
<details>

###### Refine

Remember that `Cost` is accumulative & that `Bonuses` are only added to whatever the base stats of the weapon were.

That means if you're forging your weapon from base to +5, the `Cost` will be all the Gold & Ingots from the previous and current level.

If your weapon's base might was 3, and at level 5, the integer in `Bonuses` Mt is 4, the weapon's might will be 7. Click [link](https://fe17.triangleattack.com/weapons/sword/slim_sword) to Slim Sword example if confused.

For each level you can refine your weapon, a +1 will be added to its name. This can go up to +255, the next level of refinement will restart the suffix name loop.

<img src="https://github.com/user-attachments/assets/b583bd3e-69a5-408f-8a58-41363f5bec40" />

###### Evolve

**Level** doesn't do anything, ignore it, all entries have it set as 0 anyway. Guessing it was supposed to jump to +# forges of weapons to save on numbers of inputs but was scrapped?

The Gold, Iron [Ingot], Steel [Ingot], Silver [Ingot] written here is the amount needed to change the weapon into something different.

If you're adding an item and want it to change to a different weapon, make sure it has the appropriate prefix and suffix so it matches strings and works ingame. The weapon icon will show if both ID's are written like the below:

`IID_NameOfNewWeapon`<br>
`EID_NameOfNewWeapon`

###### Exchange

**Name** is the name address the game searches for to use the name right under it for ingots.

**Operation** determines which ingot category ingot is in? Check later

**Icon** is the name of the sprite the game will use for ingots.

**To** (Ingot) means that one of these ingots will give number of ingots written in field in return.

**For** (Ingot) means that number of ingots written in field will give 1 of ingot in return.

</details>

## [Asset Table](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable)
If item isn't staff or weapon, you can ignore this section.
<details>

[If you want to make a custom model...](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding)

Many of the fields work in multiple or all Modes but in this guide we'll be describing how the general class has their Asset Table items.

[List of all fields that require strings & what is used ingame.](https://github.com/thane98/Astra/issues/36)

**Comment** doesn't do anything ingame, but setting one would be a good choice anyway to remember what that specific Asset Table item does. If you're curious on what the preexisting comments mean in English, visit the [Asset Table page.](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable)
</details>
<details>

If you made a custom model for **Mode** `1`, like [Map Weapon Models,](https://www.nexusmods.com/fireemblemengage/mods/28) you need to add an Asset Table item. Same goes for **Mode** `2`.

For all entries here, `IID_NameOfWeapon` (replace `NameOfWeapon` with actual name of weapon) is used in **Conditions**.

Generally here's what fields each **Mode** edits regarding Items.

**Mode** `1` not needed if you don't want to give it your weapon or staff a unique appearance.

 Left Hand &/or Right Hand `oWep_...`

**Mode** `2`, not needed if item has **Ignore Combat** [**Flag.**](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core)

Left Hand &/or Right Hand `uWep_...`

If weapon can attack at range, by itself or through [skills,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing#fields) you edit the **Magic** field.

| Sword | Bow | Fist | Magic |
|-|-|-|-|
| Accessory 1 Locator<br>`l_swdbox_loc`<br><br>Accessory 2 Locator<br>`l_swdgrip_loc`<br><br>Regular Sword<br><br>Left/Right Hand<br>`uWep_Sw##-Sw`<br><br>Accessory 1 Model<br>`uWep_Sw##-Sb`<br><br>Accessory 2 Model<br>`uWep_Sw##-Gr`<br><br>Engaged Sword<br><br>Left/Right Hand<br>`uWep_Sw##` or `uWep_Sw##_`<br><br>Accessory 1 & 2 Model<br>`null` | Left & Right Hand<br>`uWep_Bw##-Bw` & `uWep_Bw##-Ar`<br><br>Accessory 1 Model<br>`uWep_Bw##-Qv` or `null`<br><br>Accessory 1 Locator<br>`l_swdbox_loc` | Item 1<br><br>Conditions<br>`IID_NameOfNewWeapon;!情報;`<br><br>Accessory 1 Model<br>`uWep_Ft##`<br><br>Accessory 1 Locator<br>`l_swdbox_loc`<br><br>Item 2<br><br>Conditions<br>`IID_NameOfNewWeapon;情報;`<br><br>Left or Right Hand<br>`uWep_Ft##` | If Physical weapon, name usually starts with `WP_`.<br><br>if [weapon type](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags) is usually Physical but has [ReverseAttribute Flag](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) enabled, name usually starts with `MG_Wp`.<br><br>If Tome, name usually starts with `MG_`.<br><br>If Cannonball, name usually starts with `MG_Bullet`.<br><br>If Staff, name usually starts with `RD_`. |
</details>

## Obtaining items

There are multiple ways to obtain an item.

[Through a character's inventory](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#items)

[If it's for an emblem...](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-emblem#items)

via [Custom Lua scripts when entering Somniel](https://github.com/Raytwo/Cobalt/wiki/Custom-Lua-scripts-when-entering-Somniel)
through Somniel Item Gifts, but you'll need to use a text editor instead of [Astra as of writing,](https://github.com/thane98/Astra/issues/61) or [general chapter scripting.](https://github.com/DivineDragonFanClub/Lythos/wiki/Chapter-Scripting)

Through [skills](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Editing) with the [PickupItemCommand,](https://github.com/DivineDragonFanClub/Lythos/wiki/Skill-Commands) like `SID_お金入手_500G` & `SID_お金入手_1000G`, during chapters, skirmishes, Tempest Trials, etc.

Post battle map exploration drops, but the only new items you can obtain are [`32 - Foodstuff`s.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core)

From animals in the Somniel, but in [Astra as of writing, an Animal can only drop 1 item from their pools,](https://github.com/thane98/Astra/issues/68) even though their pools can be way, way more than 1 item.

Tempest Trials item rewards [can't be edited with Astra as of writing.](https://github.com/thane98/Astra/issues/61)

<details><summary>Shop</summary>

In vanilla:<br>the `Armory` only sells weapons<br>the `Items` shop only sells items like Vulnerary, staves, tonics, & items that allow for Class Changing &<br>the `Flea Market` sells ingots & fishing rods.

Any item, except for accessories & outfits? can be sold in the Armory, Items or Flea Market.<br>

Each section has a chapter code, beating that chapter the code stands will have the all of the items in that section added to a shop.

M stands for Main, M000-M026 are internal names for Chapters 0-26.<br>S stands for Side, 001-S015 are internal names for Paralogues 1-15.<br>G stands for God, God is the internal name for Emblems, G001-G006 are internal names for Divine Paralogues 1-6.<br>E stands for Evil, how the game internally refers to Fell Xenologue, E001-E006 are internal names for Fell Xenologues 1-6.<br>[Link](https://fireemblemwiki.org/wiki/List_of_chapters_in_Fire_Emblem_Engage) to list of all chapters.

You can also have it so that your item is added to the shop if the player has obtained a variable through playing the game. You can use a pre-existing variable or [make a new one.](https://docs.google.com/document/d/1uhYJ8Z9vgO11kLbM8P6ly0RyOTnntT910cUAJGCJN8k/edit?tab=t.0#heading=h.hd5trffohrlf) You have to write it as `ChapterCode,Variable`.

If you don't know what the variables mean, you can download [Sommie Editor](https://gamebanana.com/tools/19707) or the [FEE - Japanese Variables to English.csv](https://github.com/user-attachments/files/29548940/FEE.-.Japanese.Variables.to.English.csv) to check. Csv ile was made by someone who doesn't know Japanese, so expect inaccuracies.

In this example, an item will be added to the shop after Chapter 9 is completed.

Select `Shop` in the navbar. To add a new section with a unique chapter code, click `+` near the top left.<img src="https://github.com/user-attachments/assets/de685ff3-a920-4424-a91c-cbf9526f0831" />

Click the gray box with the three dots, `...`, beside the new chapter code, then click `✚ Add Entry`.<img src="https://github.com/user-attachments/assets/6cd21963-22d4-4fde-8e1d-44d09debbd02" />

Click `{unknown item}`.<img src="https://github.com/user-attachments/assets/cff84b08-2168-4383-a020-e9b302b19b10" />

Click the gray bar beside **Item** to set what item will be in this slot. You can type the **Name** of your item to find it quickly.

Ignore **Condition** & leave it empty, [it's not supposed to be there.](https://github.com/thane98/Astra/issues/67)

**Stock** is the amount of that item added to the shop, -1 means thats item can be bought infinitely.

Every vanilla [item sold in shops have their **Attribute**](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) set to 0, for a reason.

If 11 unique items are available & their **Attribute** is set to 1, the item won't immediately be available in a shop, & when the shop with those items is accessed, game shows something like this & freezes:<img src="https://github.com/user-attachments/assets/60f32eae-c8e9-44d0-8e94-ddfa1423a846" /></details>

<details><summary>Non player team unit dies in a chapter.</summary>

Click `Chapters`, in the top navbar, next, in the navbar below it, click `Dispos` then go click on the search bear near the top left and search the chapter you want to obtain this item on.

In the left section, you can open an Enemy or Ally section, and select the unit of your choice or make a new unit.

In the right part of the page, you'll see a section called Items, which is the inventory of that particular unit. If it's empty but ingame, unit still has items, that's because their [Character entry has items.](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-a-character#items)

Click an **Item #** search bar in the Items section, can type to find your item more easily.

Below the accompanying **Item (#) Drop**, set it to 1.

Now when that unit's HP is 0 during battle/staff use and stays 0 after battle/staff use, or when unit attempts to act on their own phase with 0 HP, they'll disappear & you'll obtain that item.

In the below picture, I went to Chapter 3 and selected Abyme.<img src="https://github.com/user-attachments/assets/22990110-0be4-463a-96e7-9fcbdc87a33d" /></details>

<details><summary>Donation</summary>

[Astra as of writing only lets you obtain 1 item per bonus item group, but you can obtain more than 1 item,](https://github.com/thane98/Astra/issues/69) by editing HubInvestment.xml

If using Astra, click `Hub` on the top navbar, then click `Material Bonus` on the navbar below it. The earliest you can obtain an item is the second level, a string holds these items. In vanilla, there's always a bonus item in at least the third level. <img src="https://github.com/user-attachments/assets/e153f9c7-f817-4208-b4e5-a4676a3d791b" />

Now you can select `Item Bonus` on the bottom navbar, to see what item the string gives, you can edit it or make a new Item Bonus group.<img src="https://github.com/user-attachments/assets/26da7262-0f9a-40dc-94ce-58c60b49cc02" /></details>

<details><summary>Fishing</summary>

When catching fish, the item caught alongside is an item with their [**Kind** being `10 - Tool` & their **Use Type** being `32 - Foodstuff`,](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) but you can catch any type of item, but there are minor issues.

When you've actually caught the fish, the item's icon under the bond fragment obtained will just be a white square if it's not any of the icons on [the left side of this page.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/212049/)

These icons within the romfs are located at

`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\icon\system\system.bundle`

& they can be accessed with the tool linked at the top.

Any non Foodstuff item with [**Kind** `10 - Tool`](https://github.com/DivineDragonFanClub/Lythos/wiki/Making-an-item#core) will go to the Tool section in the Convoy, even if they normally go to the Storehouse.<img src="https://github.com/user-attachments/assets/4569afbd-14b2-40f0-b3cb-dd08b4e21514" />

Any item with **Kind** 13-18 will be stored in the All section in the convoy. Bond Fragments have name addresses but don't have names defined, which is why there's no name.<img src="https://github.com/user-attachments/assets/14f04821-9689-451b-a577-4cef5fea0db5" />

To put these items back to where they're supposed to go, put these items in a unit's inventory, then close the Inventory menu.

To edit the fish caught item or to add a new fish. Select `Fishing` in the top navbar, then select `Fish` in the bottom navbar.

To add a new fish, select the `..` in the top left, then click `✚Add Entry`. Some fields are [enums.](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) Once you are done, click `⧉Copy` button beside the **Fish Name** bar & click `Spawn` in the bottom navbar.<img src="https://github.com/user-attachments/assets/8ae54166-c718-4c4f-a647-ac31b4c542ea" />

In `Fishing` `Spawn`, an **ID** is a slot for the fish, **Stick Type** is the fishing rod require to catch that fish in the slot.

**Stick Type**<br>`a` is Modest Rod<br>`b` is Sturdy Rod<br>`c` is Supreme Rod

**Time** is what time of the day is required to catch that slot, which can be switched by going to My Room in the Somniel & sleeping in the bed.

**Time**<br>`0` is Morning<br>`1` is Afternoon<br>`2`is Evening/Night

**Position Num** is the lake section where you can catch that **ID`. Base picture taken from [Serenes Forest.](https://serenesforest.net/engage/somniel/fishing/)<img src="https://github.com/user-attachments/assets/7850c643-24a5-4ed2-bd0a-b1843852f182" />

**Lottery Param** is the chance out of 100 to obtain the fish in that slot. The **Stick Type**, **Time**, & **Position Num** altogether make a pool. Make sure the **Lottery Param**s of the fishes within a pool combined make 100. 

The **Fish ID** is where you put your copied **Fish Name** from before, determines the actual fish in that slot.

To add a new **ID,** click `...` in the top left, then click `✚Add Entry`.<img src="https://github.com/user-attachments/assets/d87f6d28-0976-4e6b-acfa-03cf261a443c" /></details>

<details><summary>Somniel - Random New Items</summary>

You can edit this by selecting `Hub` in the top navbar & selecting `Spawn` & `Spawn Set` in the bottom navbar.

The `Spawn` section basically determines what you can encounter in certain spots in the Somniel, that could be a singular asset, character, emblem, item or a set selection pool of characters, emblems, or items. Pools are `Spawn Sets`, that & individual characters, emblems & items are set in the `AID`.

Some of the field values are enums, you can look at the [Enums and XML Flags page](https://github.com/DivineDragonFanClub/Lythos/wiki/Engage-Enums-and-XML-Flags#the-rest) for a better idea on what they do. 

In order for the item to spawn properly, the **Content Type** of the **Spawn** Spot must be 6, 8 or 9.<img src="https://github.com/user-attachments/assets/58619a5f-a527-4759-a448-155f4ce66a73" />

In `Spawn Set` **Id's**...

top bar is for `Characters`<br>top-middle bar is for `Gods`, aka Emblems<br>middle-bottom bar is for `Items`<br>bottom bar is what the official entry is.

The **Rate** is the chance out of 100 to get that item in that `Spawn Set`, make sure all **Rates** in a `Spawn Set` add to 100. The **Count** is the amount of that item you will get, 0 rounds to 1 ingame. To make a slot spawn no items, you must click the bottom **Id** bar, and put `なし`.

To add a new `Spawn Set`, click the `+` at the top left. To add a new item in a set, click any `...` in the left section, then click `✚Add Entry`.<img src="https://github.com/user-attachments/assets/6f6c8855-62db-46f6-bbdc-db62db8a9896" /></details>

## Examples
[Fates Royal Weapons](https://gamebanana.com/mods/468038)

[Fire Emblem: Heroes Weapon Pack](https://gamebanana.com/mods/676951)

[Mysterious Merchant's Bow](https://gamebanana.com/mods/617833)

[New Weapons Program](https://gamebanana.com/mods/529075)

[Map Weapon Models](https://www.nexusmods.com/fireemblemengage/mods/28)

[Astral Paralogues](https://gamebanana.com/mods/654022)

[Rin - Playable Character (P5X)](https://gamebanana.com/mods/582119)

[KripsyLahe's Emblem Mods](https://gamebanana.com/members/submissions/mods/2612648?_aFilters%5BGeneric_Name%5D=contains%2CEmblem)

[Emblem Haitaka](https://gamebanana.com/mods/653573)

[Emblem Mia](https://gamebanana.com/mods/570477)

[Emblem Crane](https://gamebanana.com/mods/580329)

## Credits
<details>

| Contributors | Contributions |
|--------------|---------------|
| [`Fire Emblem Wiki`](https://fireemblemwiki.org/wiki/Fire_Emblem_Engage) [`Serenes Forest`](https://serenesforest.net/engage/) `triabolical` | Findings |</details>