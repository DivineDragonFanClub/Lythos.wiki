This tutorial assumes that you've done at least the [costume creation](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial) tutorial. 

The other tutorials in the [series](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Series) are recommended, but not required. Note that screenshots shown here will include the tail added in [this tutorial](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Spring-Bones-Tutorial).

## What is is an oBody?
Previously in the costume tutorial, we defined a `uBody`, which is the model used for a costume in close-ups. 
<img width="744" height="594" alt="image" src="https://github.com/user-attachments/assets/6e038d5e-4efd-4b4b-bc90-3614cdd37dfa" />

This tutorial will cover how to make an `oBody`, which is the model type used on the battle map. 

`oBody` models are lower-detailed versions of the costumes - they have less geometry and lower resolution textures, since they won't really be seen up close.

<img width="200" height="153" alt="image" src="https://github.com/user-attachments/assets/37617923-2abb-4599-b50a-ad66aac3a43c" />

## Starting in Blender
By the end of this section, we'll have something that looks like this in Blender.

<img alt="image" src="https://github.com/user-attachments/assets/a5daacd4-c948-4699-a289-1afd72363026" />

### Make a copy of your current Blender project

We will be making some destructive changes to the costume, so you should make a copy of the project. 

Go to `File -> Save as` and name the new Blender file something like `unity chan obody`. 

<img width="217" height="173" alt="image" src="https://github.com/user-attachments/assets/d0512629-6a3b-4f61-bedc-b9702e8c48e2" />

### Decimate modifier

Make sure you're in `Object mode`, and select the `Hoodie`. 

<img alt="image" src="https://github.com/user-attachments/assets/252c3a4e-e3e6-4878-ad71-caa57133c103" />

Go to the modifier tab, and add the modifier called `Decimate`

<img alt="image" src="https://github.com/user-attachments/assets/d8bcbafb-9e68-4404-907d-86b09bb9d37b" />

Use `/` to focus on the Hoodie, press and hold Z, and select and release on wireframe mode.

<img alt="image" src="https://github.com/user-attachments/assets/5dc6a715-f7f0-485e-9621-2bc651f97db9" />

Now, try lowering the `Ratio` for the `Decimate` modifier. Scroll down a bit so you can see the `Face Count` at the bottom of the modifier.

<img alt="image" src="https://github.com/user-attachments/assets/1ef5c59e-00d6-4e80-a27b-56e01eccbaa3" />

<img alt="image" src="https://github.com/user-attachments/assets/36ad16b5-dccb-4b0e-a263-035da6654f8b" />

Notice how lower the number, the fewer edges there are in the wireframe.

Press and hold Z, and switch back to `Material Preview`.

We will try to find the lowest face count that doesn't break the shape of the Hoodie.

For example, 0 is clearly too low.

<img alt="image" src="https://github.com/user-attachments/assets/aea3c3fe-9e67-4b12-bbe7-839d46937cb7" />

For me, I decided on around `0.0345`. Face count is `580` - a considerable reduction from `9000`.

<img alt="image" src="https://github.com/user-attachments/assets/dfa4aec3-0348-48b1-bb89-a95a73720a9a" />

Note that the zipper is slightly detached from the Hoodie now. This will likely not be visible at normal map distances, so it's fine to leave it.

### Renaming the material
`oBodies` use a different shader than `uBodies`. So, let's rename the materials so they won't collide in Unity.

Going to the material tab, 

<img width="429" height="348" alt="image" src="https://github.com/user-attachments/assets/83692ae4-1c7c-434e-9c31-b2316346ce56" />

Rename the Hoodie and HoodieZip materials to have an _oBody ending.

<img width="430" height="221" alt="image" src="https://github.com/user-attachments/assets/32371410-2e44-4d60-8fa6-9e6bdcb35694" />

<img width="428" height="188" alt="image" src="https://github.com/user-attachments/assets/d2cf3947-7b82-4f78-b651-0d7c15053e9d" />

### Special note on the Engage skin material name
For `MtSkin`, rename it to `MtoSkin`. This ensures that skin color can be set correctly for different characters. (Technically, any name that starts with `MtoSkin` will do. For those with Ghidra and are curious, check `7101fbd60c` and `7101fbbf7c` for the details.)

### Decimating the other parts of the costume

Now, we will continue decimating the other parts of the costume, and renaming their materials. 

Also, we can delete `ShadowMesh` as `oBodies` don't need that.
<img width="368" height="167" alt="image" src="https://github.com/user-attachments/assets/1cad9cf4-4403-4c5c-86c3-eb41bd063596" />

You can also delete the `Shorts` since `oBodies` are never viewed from a low angle.

After adding the `Decimate` modifier and tweaking their values, I got something like this.

<img alt="image" src="https://github.com/user-attachments/assets/03e03f46-e6ed-42e9-bc4b-4ecc552780ec" />

If you named your objects the same and kept the same meshes as I did throughout the tutorial series, you can refer to this settings for `Decimate` on each mesh object. Feel free to choose your own values.

`Arm Wrap`: `0.05`
`Bootes`: `0.05`
`Choker`: `0.1`
`Hoodie`: `0.0345`
`Leg Brace`: `0.01`
`Shirt`: `0.05`
`Stockings`: `0.05`
`Straps`: `0.02`
`Tale`: `0.02`
`uBody_Base0AF_c000_Skin`: `0.15`

### Exporting your model

Note that you do not need to apply these modifiers for their effect to applied to the export. Keeping them un-applied will also allow you to tweak their settings later if you aren't happy. 

You can export with our [usual settings](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#exporting-the-costume), but be careful not to override your `uBody`.

It's important that you name it with something ending in `obody` so the template's import settings automatically apply some settings needed for Engage to use it as an `oBody` model.

I named mine `unity_chan_costume_obody`. 

If you look at the file size for the custom in your operating system's explorer, you might see that the new model is much smaller in size.

<img width="550" height="47" alt="image" src="https://github.com/user-attachments/assets/71db1f0e-14bf-4c10-8ea2-6a19c4d25183" />

(Note that the game's artists usually do a better job of making the model even smaller, but we're just automating the process in Blender.)

## Back in Unity

By the end of this section, you'll have something like this in Unity.

<img alt="image" src="https://github.com/user-attachments/assets/0d2e3794-44b8-4699-b3b4-01c01b3ed2d7" />

### Importing and checking the new model
Now, drag your new model into the Sample Scene.

Move it to side a bit by dragging on the arrows, so it doesn't overlap with anything else in your scene. If you don't see the arrows when `unity_chan_costume_obody` is selected, double check you have the `Move Tool` chosen in the top bar.

<img width="231" height="35" alt="image" src="https://github.com/user-attachments/assets/60b4ec0d-4e92-4662-9737-c132bae54cdf" />

<img alt="image" src="https://github.com/user-attachments/assets/62ca3871-7baf-49b5-a9c0-2140f0494775" />

#### Material
Now is a good chance to check that you renamed all of your oBody materials. If you did, the model should look grey. If you missed a material and something is in color, go back and rename it as needed.

#### Animator
Now is also a chance to check if there's an `Animator` component attached to this object.

<img width="421" height="193" alt="image" src="https://github.com/user-attachments/assets/2ac9e440-42a7-4199-ba14-f15167e9434d" />

If you don't, make sure you export the model from Blender with a filename ending in `oBody`, and re-import the model.

Note that if you check on the `uBody` version of this costume (which you worked on earlier), you will notice that it doesn't have an animator. That is expected - the `uBody` doesn't need an animator, but the `oBody` does.

<img alt="image" src="https://github.com/user-attachments/assets/d3714976-bc12-4d5e-ae6e-2692062cc399" />

### Preparing low detail textures
Let's continue by creating a set of textures for our `oBody`. They do not need to be the same resolution as our `uBody` textures since they will never be seen up close. We can base them off our existing textures.

First, locate your Textures folder in the `Project` tab. 

<img width="749" height="276" alt="image" src="https://github.com/user-attachments/assets/1debc89b-8eb5-4275-885f-a9a3208c1d54" />

With it selected, choose `Edit -> Duplicate`.

<img width="272" height="408" alt="image" src="https://github.com/user-attachments/assets/7a5cd0b9-367c-473a-a7c2-2c41e3ea1e54" />

You should end up with a new folder called `Textures 1`.

<img width="747" height="267" alt="image" src="https://github.com/user-attachments/assets/926bce5b-6464-4ef9-8b47-e3f19370bea5" />

Rename it to `Textures oBody` by pressing `Enter` and typing a new name.

With the folder selected, choose `Edit -> Select All`.

<img width="264" height="169" alt="image" src="https://github.com/user-attachments/assets/4688fadf-2dad-4ba6-b6ee-e3542aa0b486" />

With that, all textures should be selected. Depending on how many textures are in your project, it might not be exactly 21, but you will see  `(Number) Texture 2Ds Import Settings` in the Inspector.

<img alt="image" src="https://github.com/user-attachments/assets/cde29943-5cbc-4502-8114-7ef743d90fbc" />

Scroll down until you see this section in the inspector.

<img width="397" height="151" alt="image" src="https://github.com/user-attachments/assets/eea1a2bc-d505-4fc8-8131-b7b71b716bb4" />

For `Max Size`, choose `128`, then click Apply.

<img width="398" height="185" alt="image" src="https://github.com/user-attachments/assets/d0e2f495-114b-4012-9a91-3235d5f83200" />

You will see some loading, and then the textures will be lower resolution now.

### Map Shader

Let's start with the `Arm Wrap` for the oBody.

Select the Arm Wrap, and scroll down to show the Material settings.

<img width alt="image" src="https://github.com/user-attachments/assets/9a2fbecb-e030-4799-b74f-57e37b34f857" />

`oBody` materials should use the `CharaBmap` shader.

<img width="407" height="79" alt="image" src="https://github.com/user-attachments/assets/14dc73eb-db3e-43dd-bdc5-afd02c4e5369" />

Note that you can use the little slider in the bottom right in the folder view to change between list and icon mode. Choose the mode you prefer.

<img width="459" height="233" alt="image" src="https://github.com/user-attachments/assets/909a0eca-e330-49a1-83a5-67f5b189401d" />

<img width="455" height="232" alt="image" src="https://github.com/user-attachments/assets/04004f20-681a-4a1e-8d2e-1fed7fd173ac" />

Now, you can drag-and-drop your `oBody` textures from the oBody folder into this material. Note that there is no normal map for the CharaBmap shader. Make sure to to set the `Color` to `FFFFFF`.

<img alt="image" src="https://github.com/user-attachments/assets/5bc4bf24-aac3-40e5-99da-bd1deaa8f374" />

Continue doing the same for all the other materials.

For `MtoSkin`, set the color to `FFFCC9` to match Engage defaults.

You should end up with something like this now. 

<img alt="image" src="https://github.com/user-attachments/assets/0fc47b62-5a25-4c7e-ac79-c59453d3f58b" />

### Update When Offscreen? 

Unlike the `uBodies`, `oBodies` do not need the Update When Offscreen option checked.

<img width="420" height="249" alt="image" src="https://github.com/user-attachments/assets/3333475a-719d-4990-8111-513dea05accd" />

### Apply the spring bones if you have them

If you've done the [Spring Bones](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Spring-Bones-Tutorial) tutorial, you can also apply the spring bones the same way to the `oBody`, as many map models also have physics.

### Preparing the addressable

Open up the `Share` folder and its children, and make the folders needed to have this path:

`Assets/Share/Addressables/Unit/Model/oBody/Unity0AF/c000/Prefabs`

### Creating the Prefab
Drag-and-drop your oBody into this folder.

Then mark it addressable. Its name should be `oBody_Unity0AF_c000`, and the Addressable path should be `Unit/Model/oBody/Unity0AF/c000/Prefabs/oBody_Unity0AF_c000`. 

<img width="879" height="652" alt="image" src="https://github.com/user-attachments/assets/9f1b6e75-928b-4569-97f7-189484c0f505" />

As a minor cleanup, if you moved your `oBody` in the Scene View before dragging it to make a prefab, it inherited any position or rotation. 

Double-click on the new prefab you made, and select the root.

<img width="1280" height="841" alt="image" src="https://github.com/user-attachments/assets/5de0e2ee-ef04-40ee-8173-42bc0e80258d" />

In my case, the positions were not zeroed out.

<img width="423" height="99" alt="image" src="https://github.com/user-attachments/assets/19ab8c33-5095-4c98-ba8d-562c201dd076" />

Click on the three dots, and choose reset.

<img width="419" height="98" alt="image" src="https://github.com/user-attachments/assets/7a3ed724-09cc-4b1f-a05b-9e8d75df63ab" />

You will see the prefab move to the origin.

<img alt="image" src="https://github.com/user-attachments/assets/e82a33b4-9d72-43e9-8651-6e6c27cbc715" />

If you don't do this, you will end up with a funny map model that isn't centered on a tile. (Don't ask me how I know...)

<details><summary>How I know</summary>
<img width="165" height="182" alt="image" src="https://github.com/user-attachments/assets/ba648112-8e47-4620-b2d1-3a717d7bd4ec" /></details>

### Build your project!
Build your project with the usual Divine Dragon build steps.

### XML addition
For the `AssetTable.xml`, we need to add a line that tells the game to use this `oBody` costume on the map. 

Copy and paste this line under your current UnityChan costume line. 

```
<Param Out="" PresetName="" Mode="1" Conditions="AID_UnityChanSunnySideUp;女装;!チキ;!竜化;" BodyModel="oBody_Unity0AF_c000" DressModel="" MaskColor100R="0" MaskColor100G="0" MaskColor100B="0" MaskColor075R="0" MaskColor075G="0" MaskColor075B="0" MaskColor050R="0" MaskColor050G="0" MaskColor050B="0" MaskColor025R="0" MaskColor025G="0" MaskColor025B="0" HeadModel="" HairModel="" HairR="0" HairG="0" HairB="0" GradR="0" GradG="0" GradB="0" SkinR="0" SkinG="0" SkinB="0" ToonR="0" ToonG="0" ToonB="0" RideModel="" RideDressModel="" LeftHand="" RightHand="" Trail="" Magic="" Acc1.Locator="" Acc1.Model="" Acc2.Locator="" Acc2.Model="" Acc3.Locator="" Acc3.Model="" Acc4.Locator="" Acc4.Model="" Acc5.Locator="" Acc5.Model="" Acc6.Locator="" Acc6.Model="" Acc7.Locator="" Acc7.Model="" Acc8.Locator="" Acc8.Model="" BodyAnim="" InfoAnim="" TalkAnim="" DemoAnim="" HubAnim="" ScaleAll="0" ScaleHead="0" ScaleNeck="0" ScaleTorso="0" ScaleShoulders="0" ScaleArms="0" ScaleHands="0" ScaleLegs="0" ScaleFeet="0" VolumeArms="0" VolumeLegs="0" VolumeBust="0" VolumeAbdomen="0" VolumeTorso="0" VolumeScaleArms="0" VolumeScaleLegs="0" MapScaleAll="0" MapScaleHead="0" MapScaleWing="0" Voice="" FootStep="Human_M" Material="" Comment="Unity-chan tutorial costume" />
```

`Mode="1"` signifies this is a map model, and `BodyModel="oBody_Unity0AF_c000"` points to the `oBody` we just created. 

The conditions remain the same.

Save your changes.

If you have female Alear, equip the costume on her, and also equip it on another female character of your choice. 

And load up for a test!

### In-game
The costume looks good on Etie, but if you have Alear as one of her personal classes you will probably be thinking, what's up with Alear being "bald"?

<img src="https://github.com/user-attachments/assets/e68f8e61-3f1a-4087-851a-156eb5656df4" />

In her default classes, her hair is provided by her `oBody`, but our costume overrides that.

Thus, Alear's hair needs to be set by giving her a `HeadModel` of either `oHair_h051` (her default hair) or `oHair_h051h` (ponytail).

You can do so by adding this XML line. For this example, I chose to give her a ponytail.

```
<Param Out="" PresetName="" Mode="1" Conditions="MPID_Lueur;AID_UnityChanSunnySideUp;女装;!チキ;!竜化;" BodyModel="oBody_Unity0AF_c000" DressModel="" MaskColor100R="0" MaskColor100G="0" MaskColor100B="0" MaskColor075R="0" MaskColor075G="0" MaskColor075B="0" MaskColor050R="0" MaskColor050G="0" MaskColor050B="0" MaskColor025R="0" MaskColor025G="0" MaskColor025B="0" HeadModel="oHair_h051h" HairModel="" HairR="0" HairG="0" HairB="0" GradR="0" GradG="0" GradB="0" SkinR="0" SkinG="0" SkinB="0" ToonR="0" ToonG="0" ToonB="0" RideModel="" RideDressModel="" LeftHand="" RightHand="" Trail="" Magic="" Acc1.Locator="" Acc1.Model="" Acc2.Locator="" Acc2.Model="" Acc3.Locator="" Acc3.Model="" Acc4.Locator="" Acc4.Model="" Acc5.Locator="" Acc5.Model="" Acc6.Locator="" Acc6.Model="" Acc7.Locator="" Acc7.Model="" Acc8.Locator="" Acc8.Model="" BodyAnim="" InfoAnim="" TalkAnim="" DemoAnim="" HubAnim="" ScaleAll="0" ScaleHead="0" ScaleNeck="0" ScaleTorso="0" ScaleShoulders="0" ScaleArms="0" ScaleHands="0" ScaleLegs="0" ScaleFeet="0" VolumeArms="0" VolumeLegs="0" VolumeBust="0" VolumeAbdomen="0" VolumeTorso="0" VolumeScaleArms="0" VolumeScaleLegs="0" MapScaleAll="0" MapScaleHead="0" MapScaleWing="0" Voice="" FootStep="Human_M" Material="" Comment="Unity-chan tutorial costume, for Alear" />
```

After a reload,

<img src="https://github.com/user-attachments/assets/98813211-58ca-40ff-a584-adefab147d33" />

Alear is no longer bald!

If you find the Unity-chan costume to be a bit too bright  whiteon the map, you can turn down the `Hoodie` and `Arm Wrap` Material albedo to be a more grey color.

Editing the prefab directly, I set `E6E6E6`.

<img width="658" height="509" alt="image" src="https://github.com/user-attachments/assets/6471cf4a-9e82-49fc-9fa7-ac6c08fedff9" />

And back in game:

<img src="https://github.com/user-attachments/assets/012a07bd-a856-4efa-a63f-b37b3658944e" />

You now have an `oBody`!

This is the end of the Map Model (`oBody`) tutorial.

### Next things to try
For the curious:

How much can you decimate your oBody model and still have it look OK on the map?

While we reused the bones from the `uBody`, in reality `oBodies` have far fewer bones. Can you remake the `oBody` using the right boneset? 