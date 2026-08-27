### Creating the needed MSBT and XML files (Text Editor)

For this tutorial, we will be editing these files, directly with a text editor.

You can rip them from the game's files, from the `Data/StreamingAssets/aa/Switch/fe_assets_gamedata` folder.

```
AssetTable.xml
Shop.xml
Item.xml
```

If you want to skip this section entirely, you can copy the XMLs from [the finished mod](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Mod/Unity%20Chan%20Sunny%20Side%20Up.zip), and use your own Unity-chan bundle to check your work.

#### Writing the description for the costume (MSBT)
Go to your mod folder where you built the Unity-chan costume model.

Make a `patches` folder next to the `Data` folder, then create a new folder called `msbt`, then create a folder called `message`.

Then, create a folder called `us`, and then a folder called `usen` inside of that. 

The full path is `engage/mods/Unity Chan Costume/patches/msbt/message/us/usen`.

Using your text editor, create a new file in that folder called `accessories.txt`.

At the end of all of this, the folder structure should look like this:

<img width="233" height="163" alt="image" src="https://github.com/user-attachments/assets/97a7ed34-d5ed-4518-862b-486e2e48f83c" />

Inside of `accessories.txt`, put the following:

```
[MAID_UnityChanSunnySideUp]
Unity Chan Sunny Side Up

[MAID_H_UnityChanSunnySideUp]
A tutorial costume.
```

#### Making the costume an item: Item.xml
Next, we need to define an accessory Item that is associated with this costume.

In your `patches folder, make a folder called `xml`.

Then, put your `Item.xml` into the `xml` folder.

Now, open `Item.xml`, and use the Find feature to search for the text `Name="アクセサリ"` (アクセサリ is accessory in English.)

This will take you the section where the accessories are defined.

Scroll down until you find its `<Data>` section. Then, scroll down to the end of that section. 
In a vanilla game `Item.xml` file, `AID_まもりのせいそう` should be the last item, on line 1658. 

Now, copy and paste this line and paste it as the last entry.

```
<Param Out="" Aid="AID_UnityChanSunnySideUp" Name="MAID_UnityChanSunnySideUp" Help="MAID_H_UnityChanSunnySideUp" NameM="" HelpM="" NameF="" HelpF="" First="true" Amiibo="false" Asset="" CondtionCid="" CondtionSkills="" CondtionGender="2" Gid="" Price="42" Iron="0" Steel="0" Silver="0" Mask="1" />
```

It should look something like this: 

<img width="999" height="74" alt="image" src="https://github.com/user-attachments/assets/0a725cab-a2a9-4c12-8b9e-834d6bc64c19" />


Notice how the `Name` and `Help` fields match the name and description we wrote in the MSBT file.

Make sure to save your changes.

#### Making the costume available in the shop: Shop.xml

Copy `Shop.xml` in your `xml` folder, and then open it. 

Search for `アクセサリー屋` (`Accessory Shop`).

Find the `<Data>` section, and under `<Param Condition="M005" Aid="" />` (line 337 in a vanilla file), paste this line: 

```
<Param Condition="" Aid="AID_UnityChanSunnySideUp"/>
```

It should look something like this:

<img width="425" height="96" alt="image" src="https://github.com/user-attachments/assets/1c2d3604-0d71-41a9-8f3d-0d8006d5364d" />

Notice how this `Aid` matches what we defined in the `Item.xml` file.

Make sure to save your changes.

#### Telling the game how to use the costume on charaacters: `AssetTable.xml`

Copy `AssetTable.xml` into your `xml` folder, and open it.

Search for the string `<Param Out="" PresetName="" Mode="2" Conditions="PID_ウマ;"`. In a vanilla file, this is on line 3581.

Then _above_ that line, add the following line:
```
<Param Out="" PresetName="" Mode="2" Conditions="AID_UnityChanSunnySideUp;女装;!チキ;!竜化;" BodyModel="" DressModel="uBody_Unity0AF_c000" MaskColor100R="0" MaskColor100G="0" MaskColor100B="0" MaskColor075R="0" MaskColor075G="0" MaskColor075B="0" MaskColor050R="0" MaskColor050G="0" MaskColor050B="0" MaskColor025R="0" MaskColor025G="0" MaskColor025B="0" HeadModel="" HairModel="" HairR="0" HairG="0" HairB="0" GradR="0" GradG="0" GradB="0" SkinR="0" SkinG="0" SkinB="0" ToonR="0" ToonG="0" ToonB="0" RideModel="" RideDressModel="" LeftHand="" RightHand="" Trail="" Magic="" Acc1.Locator="" Acc1.Model="" Acc2.Locator="" Acc2.Model="" Acc3.Locator="" Acc3.Model="" Acc4.Locator="" Acc4.Model="" Acc5.Locator="" Acc5.Model="" Acc6.Locator="" Acc6.Model="" Acc7.Locator="" Acc7.Model="" Acc8.Locator="" Acc8.Model="" BodyAnim="" InfoAnim="" TalkAnim="" DemoAnim="" HubAnim="" ScaleAll="0" ScaleHead="0" ScaleNeck="0" ScaleTorso="0" ScaleShoulders="0" ScaleArms="0" ScaleHands="0" ScaleLegs="0" ScaleFeet="0" VolumeArms="0" VolumeLegs="0" VolumeBust="0" VolumeAbdomen="0" VolumeTorso="0" VolumeScaleArms="0" VolumeScaleLegs="0" MapScaleAll="0" MapScaleHead="0" MapScaleWing="0" Voice="" FootStep="Human_M" Material="" Comment="Unity-chan tutorial costume" />
```

It should look something like this:

<img alt="image" src="https://github.com/user-attachments/assets/a92add5c-f463-4e67-bd46-7b9a86e20acc" />

Notice how we have set `AID_UnityChanSunnySideUp` in the `Conditions`, which matches the item we defined earlier. We have also set `DressModel` to `uBody_Unity0AF_c000` with is the bundle name we defined in Unity.

When a character is wearing this costume, this condition will match, and the character will use the `DressModel` `uBody_Unity0AF_c000`.

Note that in this position in the AssetTable, this costume will be worn by the character even when she is engaged.

Make sure to save your changes, and continue [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-costume-%E2%80%90-First-in%E2%80%90game-test-and-edits).
