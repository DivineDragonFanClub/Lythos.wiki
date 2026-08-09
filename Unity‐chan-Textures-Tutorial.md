This tutorial covers how the multimaps provided in the [Unity-chan costume tutorial](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial) were made.

It's recommended that you do the costume tutorial first before starting this tutorial. 

## Required Program
1. [Substance Painter](http://substance3d.adobe.com/). Currently, the tutorial only contains instructions for Substance Painter, which is a paid program.

## Starting Files
1. [Original `Unity-chan Sunny Side Up!` textures.](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Texture%20Tutorial/Texture%20Tutorial%20Textures.zip) Note that these are different from the textures in the costume tutorial - they are not processed yet and come straight from the original Sunny Side Up! project.
1. [Engage skin textures](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Texture%20Tutorial/MtSkin_Textures.zip). These are the same as what are in the Unity project, but in a split into a form usable by Substance Painter. We used [this tool](https://github.com/BadAtGames26/feemultitool) by BadAtGames26 to create these.
1. The Unity-chan costume fitted over the Engage base body:
* If you're coming from the Costume tutorial, there is nothing to download. You should use the Unity-chan FBX you made yourself for this tutorial.
* If you're starting fresh from this tutorial, you can use [this](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Texture%20Tutorial/unity_chan_costume.fbx.zip). 

## Substance Painter

At the end of this tutorial, you will have something that looks like this in your Substance Painter project:

<img alt="image" src="https://github.com/user-attachments/assets/387071be-9827-4777-be59-6c412f9ed9af" />

### Downloading Moonling's Shaders

Download Moonling's Substance Painter shaders from [here](https://github.com/VelouriasMoon/FE-Engage-SP).

Press the green Code button, then choose Download ZIP.

<img width="452" height="378" alt="image" src="https://github.com/user-attachments/assets/fa48d852-a243-427c-84f2-8035c77de1c3" />

Then follow the instructions [here](https://github.com/VelouriasMoon/FE-Engage-SP#setup) to get them setup.

### Project setup
Start Substance Painter, then go to `File -> New Project...`, then pick the `FE-Engage-V2` Template.

<img width="295" height="65" alt="image" src="https://github.com/user-attachments/assets/ec2d116f-3423-4580-9c18-9878be25650b" />

<img width="543" height="236" alt="image" src="https://github.com/user-attachments/assets/2564705c-be98-46df-8545-0b2de8e237fd" />

The window should now look like this:

<img width="732" height="783" alt="image" src="https://github.com/user-attachments/assets/5d7a2d41-5c04-429b-bc43-71228cc20653" />

Notice that for `3D mesh`, right now it says _No file selected_.

Click the `Select...` button and choose the Unity-chan FBX that is in your Unity project. (In the tutorial, we put the FBX into Unity on [this step](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume:-Building-the-costume-in-Unity#bringing-in-the-unity-chan-fbx-file).

Now the window should look like this: 

<img width="720" height="783" alt="image" src="https://github.com/user-attachments/assets/108b541e-d0ea-4f88-a55c-398a61ab0874" />

Click the `Create` button to continue.

You should see something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/64560566-3017-4945-9b38-f7359c95225e" />

The left is a 3D viewport which shows the model, and the right is a 2D viewport showing the texture for the currently selected Texture Set.

### Bringing in the textures

Choose `File -> Import resources...`

<img width="275" height="324" alt="image" src="https://github.com/user-attachments/assets/cb4ee719-93e7-4b0b-accb-fa4ec0f18cfa" />

A window like this will show up:

<img width="783" height="745" alt="image" src="https://github.com/user-attachments/assets/f7c065b0-c160-4373-a843-335903fce530" />

In your operating system, go to the folder where you downloaded the textures for this tutorial, and drag-and-drag all of the textures into this window. 

With all the textures in, it should look like this:

<img width="783" height="745" alt="image" src="https://github.com/user-attachments/assets/9c0a769b-d5ee-4e1b-a136-202ee50d5ae4" />

Click the first texture's name, then holding the shift key, click on the last texture. 

They should turn dark from being selected.

<img width="783" height="745" alt="image" src="https://github.com/user-attachments/assets/d37b546b-9ce0-4cef-a262-b4919399dbb5" />

Then, on the first texture, click on the box that says `undefined`, and choose `Texture`.

<img width="202" height="141" alt="image" src="https://github.com/user-attachments/assets/d846174b-f6a6-42e5-a138-e2f0e1278278" />

All entries should now say `Texture`.

<img width="783" height="745" alt="image" src="https://github.com/user-attachments/assets/cdec30e0-8f19-40b1-a672-21a3837a5434" />

Click `Import` at the bottom of the window to continue.

You should see a bunch of textures show up now in the Assets window.

<img alt="image" src="https://github.com/user-attachments/assets/b8ecb10c-9ed9-4ecf-9e2a-c06674124bcd" />

If you don't see the Assets Window, use `Window -> Reset UI`. 

<img width="166" height="213" alt="image" src="https://github.com/user-attachments/assets/1bc4b833-9347-492b-835d-0e2bedcae6b3" />

### Applying textures

Find the `TEXTURE SET LIST` in the upper right corner (if you don't see it, use `Window -> Reset UI`), and put your mouse right between the two panels.

<img alt="image" src="https://github.com/user-attachments/assets/e74d9698-a807-4a17-977a-99d88283e018" />

Click and drag down until you can see all the names in this list.

<img width="327" height="501" alt="image" src="https://github.com/user-attachments/assets/116d179e-50db-4037-84bb-e1e016e2617f" />

Where do these names come from? These are the [material names](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#wait-where-did-these-material-names-come-from).

Click on `Skin` in the list.

<img width="334" height="287" alt="image" src="https://github.com/user-attachments/assets/2cdf8cd0-bf36-4341-93ca-254829339d96" />

Then, find `UCSSU_Body_Base` from the Assets Panel.

<img width="404" height="620" alt="image" src="https://github.com/user-attachments/assets/1e82f8ff-cfbc-4680-8ed8-ade329df65e1" />

Drag-and-drop it into the `LAYERS` tab. 

<img alt="image" src="https://github.com/user-attachments/assets/96d51df9-34bb-4ccf-99b0-dd1a24c87bb8" />

From the options, choose `Base color`

<img width="321" height="295" alt="image" src="https://github.com/user-attachments/assets/c44bf402-ca0f-4343-90ad-c5eb4ec7d270" />

Notice how we now see this texture on the 3D model on the left, and also see it as a flat texture on the right.

<img alt="image" src="https://github.com/user-attachments/assets/28802f9d-c01f-41ca-9930-7716c3f52df8" />

However, things look a little washed out right now.

### Adding the needed parts for the material

Click on the paint bucket icon.

<img width="327" height="152" alt="image" src="https://github.com/user-attachments/assets/c64960cc-3e6b-42c5-aafa-fd33c5ccd40c" />

This will create and select `Fill Layer 1`. The clothing color will disappear as well, as it is being covered by this layer. We will fix this.

<img alt="image" src="https://github.com/user-attachments/assets/a5866378-c87a-434d-a7c5-a7e3fccbe336" />

Scroll down in the `PROPERTIES - FILL` window until the `MATERIAL` section is visible. 

<img width="328" height="719" alt="image" src="https://github.com/user-attachments/assets/fc030bdf-71c1-4f4d-ac0f-37d1c5ba724b" />

Notice how `color` is selected, but nothing else is.

Toggle `color` off, and everything will return to how it was before. Now, the `UCSSU_Body_Base` is providing the color again.

<img alt="image" src="https://github.com/user-attachments/assets/9d47c5bb-5cca-43d3-aeb6-e0e09ba2faa9" />

Now, toggle `metal`, `rough`, `nrm`, and `ao` on. Things should looks a lot better!

<img alt="image" src="https://github.com/user-attachments/assets/a16c6b79-9324-48c3-8cf4-a5bf8bb971ed" />

Now, the `UCSSU_Body_Base` is providing the color, and this fill layer is providing the rest. With the needed components, the render preview looks better.

### Saving the project
You can save the project any time with `File -> Save`. 

<img width="271" height="220" alt="image" src="https://github.com/user-attachments/assets/14194b44-7d7d-4582-8314-a6d5ecb80388" />

Name your project something suitable.

### Camera controls

Put your mouse over the 3D view, and use the scroll wheel to zoom in and out.

<img width="602" height="958" alt="image" src="https://github.com/user-attachments/assets/62a0a281-f63d-43eb-a403-cf29fddd3147" />

Press alt and left click the mouse to orbit the camera.

<img width="596" height="958" alt="image" src="https://github.com/user-attachments/assets/ba28c501-094e-46a7-bc43-0e0e63f00d5b" />

Press alt and click the middle mouse button to pan.

<img width="600" height="956" alt="image" src="https://github.com/user-attachments/assets/2962f347-fdc7-444b-838f-5d9863f8059c" />

Press the `F` key to fit the model in view. 

These same controls work in the 2D texture view as well!

## Continuing with the rest of the textures
Repeat what we did above with the `Boots` and `Hoodie`.

Note that we included some variation textures, file names ending in `_Base`, `_1st`, and `_2nd`. In the costume tutorial, we used the `_Base` textures. While this tutorial will continue using the `_Base` textures, you are feel to use the variation you like.

You should have something that looks like this now:

<img alt="image" src="https://github.com/user-attachments/assets/28f97340-6ab1-488f-ac5f-50496c5911be" />

Notice how there is a `UCSSU_Hoodie_NRM` texture. Sometimes, models will come with a normal map, but not always. Notice how even for Unity-chan, not every texture has a corresponding normal map file. 

Since we have it, let's use this as the normal map.

<img width="320" height="713" alt="image" src="https://github.com/user-attachments/assets/c4d77261-ae8f-4347-a35d-d63495f03788" />

Drag-and-drag `UCSSU_Hoodie_NRM` into the layer panel.

<img width="327" height="362" alt="image" src="https://github.com/user-attachments/assets/c9235243-d3ce-4d6d-ba5e-f7d609a9cff8" />

<img alt="image" src="https://github.com/user-attachments/assets/029597b1-7ad3-452b-a6d4-4893453240fd" />

To better see the effect of the normal map we just applied, zoom into the hoodie a bit, click on the Eye next to the `UCSSU_Hoodie_NRM` layer.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/114fdb21-8831-45cf-b6bb-6ee8d641297a" />

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ee589c57-fa6d-4e55-9fc4-11f41c020312" />

Notice how there are increased details and shadowing when the normal map is on. Normal maps help add some virtual detail to a model. 

### Light control

Hold shift and right click and drag, in either the 2D or 3D view to move the light.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/96e57d0e-fe15-4e31-8f33-991671707830" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/42b84a86-45b0-485c-b5f2-1e3c8aa4bd5e" />

### HoodieZip and metallic

For `HoodieZip`, let's use the same `UCSSU_Hoodie_Base` as the Base color and `UCSSU_Hoodie_NRM` as the Normal map.

Also make a fill layer for the `HoodieZip`, and enable `metal`, `rough`, `nrm` (even though we are providing a normal map, we will be using it for the demonstration), and `ao`.

You should see something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/b5cf17ea-f200-46ed-b6cc-0ec945fe8514" />

Hide and show the normal map to see the difference it makes for the zipper's 3d effect.

<img alt="image" src="https://github.com/user-attachments/assets/cab55ad8-5bcd-490d-8d44-2740a9f06aec" />

Now, while the zipper responds to light pretty well now, it lacks a bit of a metallic glint that a real zipper would have. 

With `HoodieZip` selected in the Texture Set List, choose the fill layer we made again.

Scroll down until the `Metallic` and `Roughness` gradient sliders are visible. If you don't see their sliders, make sure `metal` and `rough` are enabled above. 

<img width="327" height="950" alt="image" src="https://github.com/user-attachments/assets/2253c197-d25c-4371-bb41-61ccfba6f266" />

Crank `Metallic` to max white (`1`).

<img width="287" height="87" alt="image" src="https://github.com/user-attachments/assets/56d141a0-58ff-41f9-a30c-17a23de73830" />

Notice how in the preview, it looks more metallic.

<img alt="image" src="https://github.com/user-attachments/assets/e60dbefc-5ed6-4fbb-9cd0-29f15234d4a0" />

Rotate the light a bit with Shift and right mouse drag to examine the reflective effect.

<img alt="image" src="https://github.com/user-attachments/assets/693eeb8a-dadd-4c5b-9325-32a7083b1e8e" />

Now, with an eye on the preview, change the roughness. Notice how the metal becomes rather flat looking if the roughness is up at `1`.

<img alt="image" src="https://github.com/user-attachments/assets/c770509b-6080-4721-99c6-3506e13d38ff" />

Try experimenting with different combinations of roughness and metallic values to get different types of metallic effects!

### Creating a texture for the shirt

Unity-chan doesn't have any regular textures for the shirt. We can make a simple black shirt for her. 

Select `Shirt` in the Texture Set List, and create a fill layer, but instead of choosing our usual options, click `Material mode` instead.

<img width="406" height="216" alt="image" src="https://github.com/user-attachments/assets/6d7a26f3-2779-4f8a-b3e1-ba46c0c221ea" />

This panel will then show up:

<img width="364" height="357" alt="image" src="https://github.com/user-attachments/assets/d1dcf8d2-9939-4e38-9e8a-1904f3d9333b" />

Search for the Jersey fabric, and select it. (If you don't have this material, you can try another fabric or cloth material!) 

<img width="555" height="498" alt="image" src="https://github.com/user-attachments/assets/a53f02a2-f470-4c6e-be32-a68224ab476c" />

Once it's applied, you'll see something like this.

<img alt="image" src="https://github.com/user-attachments/assets/dbaa0203-32de-41b9-afa7-cc6d2827a442" />

Turn off `height` and turn on `normal`.

Scroll down until you can see the `Fabric Color` and choose a dark black, something like this.

<img width="317" height="605" alt="image" src="https://github.com/user-attachments/assets/d771c2d6-3243-4659-8787-f7f57a25614f" />

Zoom in and you should see some detail on the shirt! You can play with the other Parameters and see what you can get.

<img alt="image" src="https://github.com/user-attachments/assets/4a06e7b4-8a9c-4041-90e6-8919fa7d784d" />

### Giving the skin some color

Now, import the MtSkin textures if you haven't already. Remember to set their type from `undefined` to `texture`.

Notice how instead of one file for the multi, we have multiple files. These are the multimap separated into different color channels. To learn more about the multimap, see [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Costume-References#understanding-the-multimap).

Here we'll go over another way to set textures instead of having a layer for each.

Start by clicking `MtSkin`, and clicking on `Main shader`. 

Change it to `Skin shader`.

<img width="368" height="164" alt="image" src="https://github.com/user-attachments/assets/9fe1437e-c976-4c76-a743-533c1eff9684" />

You should see something like this now. Notice how the skin color changed.
<img width="860" height="967" alt="image" src="https://github.com/user-attachments/assets/57670204-1633-4fd9-bf78-03c9d34a937c" />

Then, make a new `Fill layer`.

<img width="333" height="781" alt="image" src="https://github.com/user-attachments/assets/71a55b52-258b-41b2-947d-b9a674bbc059" />

Scroll down to the material section if it isn't showing currently.

Click on `Base color`, search for MtSkin, and choose the Albedo.

<img width="364" height="436" alt="image" src="https://github.com/user-attachments/assets/46d19795-e4ac-4288-83b5-9342490cccb8" />

<img width="572" height="562" alt="image" src="https://github.com/user-attachments/assets/8688c791-946f-4de4-bd08-02dcc7860d7f" />

Now, turn on `metal`, and, then click Metallic.

<img width="314" height="431" alt="image" src="https://github.com/user-attachments/assets/8e5595d9-590d-46d5-83e8-94b350193b64" />

Search for `MtSkin_Multi_Green` and set that.

Repeat these steps for 
- `rough`, assigning `MtSkin_Multi_Red`
- `nrm`, assigning `MtSkin_Normal`
- `ao`, assigning `MtSkin_Multi_Blue`
- `op`, assigning `MtSkin_Multi_Alpha`

You will end up with something like this:
<img width="635" height="972" alt="image" src="https://github.com/user-attachments/assets/275152b5-7b18-4f4d-9213-bde84d9a464e" />

Note that not every assignment changed the look of the skin. That means that they are unused, but we assigned them as an exercise to match what the vanilla game has.

To see the effect of each, you can unassign the texture with the `x` button and control-Z to undo it.

Now, try toggling the `Ambient occlusion`.

Notice how there is subtle shadowing on the legs when the `Ambient occlusion` texture is applied, vs when it's just a flat color without the texture.
<img width="400" alt="image" src="https://github.com/user-attachments/assets/766ecd53-b8b0-4ee6-8274-0f36e0f8ee1c" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/69e5e228-ac0e-4588-9d04-8b3f99a9e7a7" />

We are to create this same effect for the rest of the costume.

## Baking Ambient Occlusion

Save your project if you haven't in a while. 

In the upper right corner, there is a button that looks like a (baked) Croissant. Click it to switch to [Baking mode](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/baking/baking-interface).

<img width="709" height="236" alt="image" src="https://github.com/user-attachments/assets/7282f8b9-9c02-4285-b74c-5d276a1fba61" />

Baking mode lets us create new textures of various types based on the model. However, we don't need to bake all of the maps right now.

With `MtSkin` selected in the sidepanel, go down to the `Mesh Map Bakers` section. 

<img width="396" height="782" alt="image" src="https://github.com/user-attachments/assets/4e742a4f-69d7-4e2b-9903-3e0521da6810" />

Uncheck everything except `Ambient occlusion`. You can left click and drag your mouse to uncheck multiple checkboxes at the same time.

Then, in this menu, choose `Apply checked to all Texture Sets`.

<img width="610" height="325" alt="image" src="https://github.com/user-attachments/assets/2d5ad7cc-4d40-4fd1-a406-81feffa806f6" />

With `Ambient occlusion` still selected, look for the `Mesh map settings` and turn the `Secondary rays` up to `256`. (This setting will also be applied automatically to the other texture sets.)

<img width="365" height="108" alt="image" src="https://github.com/user-attachments/assets/ae5ddbdd-96ec-4bd5-88d2-79ca91b056ab" />

Now, the bake button should say Bake (6) on it. Click it.

This make take a moment...

<img alt="image" src="https://github.com/user-attachments/assets/649920fc-7e3e-401d-ab23-90c645e2b119" />

but when it's done, you will see a Unity-chan with some shadowing effects on it.

<img alt="image" src="https://github.com/user-attachments/assets/ac0ae8e3-62be-4c3b-951d-351ef679964f" />

We are done with Baking mode for now. Click on the Brush icon in the upper right corner to return to the previous view.

<img width="248" height="115" alt="image" src="https://github.com/user-attachments/assets/ff8f9095-6974-4d1d-b13a-ec75dd9065e0" />

## Assigning our Ambient occlusion maps

Back in painting mode, let's use the maps we just baked. 

With MtSkin selected, replace the `Ambient occlusion` texture with the one we just baked. The baked texture will have the name `ambient occlusion MtSkin`.

<img width="369" height="431" alt="image" src="https://github.com/user-attachments/assets/2930fc12-2087-4491-8d45-66f837b9d2c8" />

Notice how the before (left) and after (right) here look different, with the costume now also casting some shadow on the legs.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/db96ebee-b0ed-4335-bb5f-624b13342a2d" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/7feadeed-0e34-4862-bcfa-cbb3aef03ee2" />

Now, going through the rest of your Texture sets, apply the baked Ambient occlusion map to each of them. You can reuse the Fill Layers we created earlier in them. Be careful not to confuse `Skin` (which is Unity-chan's material) and `MtSkin` (which is Engage's actual skin.)

As an example, here is what I did with the Boots.

<img width="332" height="1008" alt="image" src="https://github.com/user-attachments/assets/760878b5-0bfe-44ca-a6cb-ac562b5f800c" />

(For the Shirt, you will need to create a new Fill layer, as we have the fabric material applied already.)
<img width="337" height="733" alt="image" src="https://github.com/user-attachments/assets/4ab4a2f8-8e47-406c-a9dd-406f1df47a29" />

Instead of searching in the popup window for the texture you want, you can also pick them from the Assets panel.

Choose `Project` from this dropdown,

<img width="264" height="341" alt="image" src="https://github.com/user-attachments/assets/156b4b8d-a46c-47ca-82a2-5dee7bcc69db" />

And clear your filters if you have any by choosing `Show all`

<img width="261" height="317" alt="image" src="https://github.com/user-attachments/assets/8cb1f990-ad87-44c4-9ab4-796df5574853" />

Now you can drag-and-drop the textures into the `Ambient occlusion` box. 

With everything applied, you should have something that looks like this now:

<img alt="image" src="https://github.com/user-attachments/assets/78903832-84d0-4b9d-8727-8d99b6108fe6" />

## Making parts of the boot metallic 

In my interpretation, the X parts on the boots should have a bit of a metallic glean to them.

<img width="400" height="491" alt="image" src="https://github.com/user-attachments/assets/31df2305-d53a-4e14-8c4a-ccaa5cac52d0" />

However, if we turn up the Metallic value for `Boots` like we did for `HoodieZipper`, the entire boot becomes metal-looking.

<img width="435" height="507" alt="image" src="https://github.com/user-attachments/assets/05044d01-197b-4bed-89a5-4047f60c4f69" />

Are we out luck since there isn't a convenient texture set like `HoodieZip`?

Not quite!

## Masking

Masks allow us to limit the effect of a layer to specific parts.

First, make sure you have the `Boots` texture set selected, and make a new Fill Layer. Double click on its name to name it `Metal Parts`.

<img width="324" height="492" alt="image" src="https://github.com/user-attachments/assets/fa2dd837-be75-469b-a845-66cb0a7f1e4c" />

Down in Material, enable `metal` and `rough`. 

<img width="336" height="433" alt="image" src="https://github.com/user-attachments/assets/5394dad8-4426-4611-a858-98f2cde385a8" />

Now, with `Metal Parts` still highlighted, click the `Add Mask` button and choose `Add black mask`

<img width="368" height="271" alt="image" src="https://github.com/user-attachments/assets/ca92d5bb-9ef8-4bdf-a857-3c78950fc4cd" />

Nothing will change in the viewport, but in next to `Metal Parts`, you'll see a little mask icon surrounded in blue. 

<img width="334" height="64" alt="image" src="https://github.com/user-attachments/assets/083e5350-0c0b-4dc8-9478-7bd76c0e676f" />

Notice that the properties window has changed as well, 

<img width="333" height="783" alt="image" src="https://github.com/user-attachments/assets/ced7720b-8d8a-4767-be5d-3a580bbc90ab" />

If you click the black next to the mask icon, you'll select the layer again with our familiar material.

<img width="326" height="771" alt="image" src="https://github.com/user-attachments/assets/305533be-f6b5-4fae-a15e-8dfc22638e4a" />

Bump up Metallic to a high value.

Notice that even as we do this, the boot is not becoming all metallic like last time. This is because the effect of this layer is being "masked" by the mask we just made.

<img alt="image" src="https://github.com/user-attachments/assets/8419133b-73fb-41f4-b162-7726350d5a68" />

Reselect the mask by clicking on it.

<img width="340" height="59" alt="image" src="https://github.com/user-attachments/assets/66b42404-86ac-4446-aa63-23a5f175ed2a" />

In the top corner of the 2D view, click the dropdown that says "Material" and scroll down to "Mask".

<img width="196" height="257" alt="image" src="https://github.com/user-attachments/assets/fd1db112-88c4-4b75-887d-3d608410114b" />

Notice how the viewport changes, and we indeed see a black blob over the boots. 

<img width="1272" height="961" alt="image" src="https://github.com/user-attachments/assets/4dcce31c-c5e4-437a-b0cc-e8112e8e3fa9" />

Now for our first painting - make sure that Paint is selected in the upper left corner. You can also press `1` on your keyboard to select this tool.

<img width="292" height="230" alt="image" src="https://github.com/user-attachments/assets/7fc14827-d119-4a09-aad4-998f16979579" />

And try to click on one of the Xs on the boot to paint it.

You might end up with something like this:

<img width="1271" height="960" alt="image" src="https://github.com/user-attachments/assets/670bb375-7882-44ed-9405-1c829b433ebd" />

Notice how even though you were painting only one part of the boot, a bunch of other parts of the boot got painted too. This is because these parts of the boot share the same UV mapping. 

Now, to see what this masking did, use the same dropdown you used to switch _to_ Mask, and go back to Material mode.

<img width="191" height="255" alt="image" src="https://github.com/user-attachments/assets/96a56499-dd9f-47e6-993b-89c3827b93e6" />

Now if you go back to the layer's fill properties and try cycling the metal value, you'll see only the parts where we painted white, respond to that change. So, black is blocking, and white is letting the effect of the layer through.

<img width="1599" height="971" alt="image" src="https://github.com/user-attachments/assets/fd18f822-ef01-403b-b802-a53b867d69dc" />

<img width="1587" height="964" alt="image" src="https://github.com/user-attachments/assets/af0f3e71-0f12-4b9e-b08b-eef3f6991654" />

However, going back Map mode to check what we did, while the mask worked, it was quite imprecise.

<img width="496" height="561" alt="image" src="https://github.com/user-attachments/assets/d50b3178-b035-497c-894c-bca920f926fd" />

Luckily, there's a better tool for this kind of task.

Right click on mask, and choose `Clear mask`. 

It should now reset to all black. 

<img width="357" height="362" alt="image" src="https://github.com/user-attachments/assets/1b61b1d6-9d81-4aad-9d68-9565634cbf1d" />

<img width="1519" height="964" alt="image" src="https://github.com/user-attachments/assets/9ea10e70-c929-4513-a0eb-cf414f8ca308" />

### Polygon Fill

In the left panel, click on the [Polygon Fill](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/painting/paint-tools/polygon-fill) option. You can also select it with `4` on your keyboard.

<img width="116" height="237" alt="image" src="https://github.com/user-attachments/assets/f6a41526-75ed-4ba3-8ce2-1c4be8a1c9e2" />

Notic that a red grid appears over the model and the texture.

<img alt="image" src="https://github.com/user-attachments/assets/42442244-dc6d-4180-bd10-b26aeb772365" />

Right click anywhere in the viewports, and choose the 4th option, called `UV Chunk Fill`.

<img width="688" height="527" alt="image" src="https://github.com/user-attachments/assets/9703c65e-2bd9-4ba4-91be-a52934470734" />

<img width="355" height="120" alt="image" src="https://github.com/user-attachments/assets/768adc37-66e7-4e91-96eb-efe7d86830e3" />

Now, find the X shape in the 2D panel, and click anywhere in it.

<img width="397" height="444" alt="image" src="https://github.com/user-attachments/assets/aa2482f4-9fc5-4b8d-9ccc-e1362bfa7e34" />

You should see the areas of white light up in both the 2D and 3D panel.

<img alt="image" src="https://github.com/user-attachments/assets/612f8ef3-4ccf-4a21-8fc9-0ee20745e07c" />

Switch back to Material view.

<img width="207" height="260" alt="image" src="https://github.com/user-attachments/assets/8414fe07-2d8c-4c98-867e-974e8246f646" />

Now click on the black rectangle next to the `Metal Parts` mask.

<img width="342" height="50" alt="image" src="https://github.com/user-attachments/assets/2fd7c0e4-b695-4a84-9abb-f060c372ccfd" />

Notice that the red grid is now gone. 

<img alt="image" src="https://github.com/user-attachments/assets/ae9cc2a3-65e2-4f5c-b82f-a25689de3ee9" />

Go back to the material options, and slide the Metallic slider around a bit. You can also change the roughness.

Notice that now, only the Xs on the boot change visually.

Now let's make these dots also metallic.

<img width="208" height="231" alt="image" src="https://github.com/user-attachments/assets/a12b3248-2b96-4d6c-a120-cdc60d1550ac" />

Selecting the mask again, and going back to the mask view option, since there isn't an easy thing to find in 2D view, this time try selecting the area directly in the 3D viewport using `Polygon Fill`.

<img alt="image" src="https://github.com/user-attachments/assets/d04bff6a-080c-4a3a-ada8-b5800c518397" />

Notice that no matter how carefully you click, you will end up selecting quite a bit more than you intended.

<img alt="image" src="https://github.com/user-attachments/assets/a56dde06-ceb9-4372-b754-f0f67bf5fb48" />

<img alt="image" src="https://github.com/user-attachments/assets/a186e278-1070-4928-b00e-8c839bc30d14" />

This happens because in the 3D viewport, the `Polygon select` tool selects through the model, hitting things in the back. This is a [known limitation](https://community.adobe.com/questions-59/prevent-poly-fill-from-affecting-faces-hidden-from-the-camera-628292) of the tool.

First, let's make sure to color all of the dots white. 

<img width="342" height="495" alt="image" src="https://github.com/user-attachments/assets/d89dc07e-846d-449a-b248-929b39ad8654" />

Now, let's restore the unwanted parts to be black.

In the topbar, click the `Invert grayscale` button to change the `Polygon fill` tool deselect mode. You can also do this switch quickly with the `X` key.

<img width="318" height="116" alt="image" src="https://github.com/user-attachments/assets/39649019-af60-429e-8e7b-d55c3e10e314" />

Make sure the color in the rectangle is black.

<img width="300" height="47" alt="image" src="https://github.com/user-attachments/assets/c46fab04-bd7b-4490-8fb4-a2c2d22378de" />

Then, in the 2D panel, click on the parts that we didn't intend to color white.

<img alt="image" src="https://github.com/user-attachments/assets/0be4b61b-5609-44c0-9799-724b2ac45ce3" />

You should end up with something like this.

<img alt="image" src="https://github.com/user-attachments/assets/50603afc-f884-4596-bbbe-7183ba08ed7d" />

By the way, those four dots where actually here right next to the X.

<img alt="image" src="https://github.com/user-attachments/assets/6d32ae81-e825-44cd-bcd7-2079d3a4a6f9" />

When possible, we should try to do Polygon selections in the 2D window.

Let's also make this fastener masked white.

<img width="1048" height="526" alt="image" src="https://github.com/user-attachments/assets/f89cbeee-6d37-42fe-8e55-d4ca5fb69fe5" />

Returning to Material view mode, you can check your our work now by tweaking the metallic settings to your liking.

<img alt="image" src="https://github.com/user-attachments/assets/110a961b-6148-4d08-8546-b3783c89e5f4" />

When you are happy, save your project.

### Exporting the textures

To export these textures for use in Unity, go to `File -> Export Textures`

<img width="278" height="380" alt="image" src="https://github.com/user-attachments/assets/d29aee27-085c-4ae0-94f4-00bbdfcb815c" />

A window should pop up.

<img alt="image" src="https://github.com/user-attachments/assets/fc18bedf-692e-4f83-93c4-9f7d703fc793" />

Now, click on the dropdown next to `Output template`.

Scroll down until you find Engage, and select it.

<img width="732" height="236" alt="image" src="https://github.com/user-attachments/assets/44d7f5fc-c85a-49f6-9385-08e0768b227b" />

For output directory, you can set it to be directly inside your Unity project, under the `Textures` folder we [made previously](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#applying-the-textures). Whenever you export textures from Substance Painter, Unity will automatically update them. You don't need to update your Unity prefab or materials for textures you have already applied. If you don't have a Unity project yet, feel free to export anywhere else.

Go to the `List of Exports` tab to double check what we're outputting. This tutorial doesn't make use of the Emission map, but it's fine to also output it (they will fail harmlessly).

<img alt="image" src="https://github.com/user-attachments/assets/d1e1d0fa-9c6d-4820-85db-20b586d956b8" />

Now, click Export, and wait a moment. 

<img alt="image" src="https://github.com/user-attachments/assets/042f6626-32e4-49ee-8641-1e8041135f1b" />

And the materials are ready for use!

This is the end of the tutorial.

## Continued iteration ideas

This section will be less of a tutorial and just random ideas to try!

### Play with different color sets

Here's changing all the base colors to be the _2nd set.

<img alt="image" src="https://github.com/user-attachments/assets/64364048-ba28-4c3a-a459-d18be48a096b" />

You can also try making your own color sets in an image editor. 

### Draw something on the shirt

The shirt doesn't have to be a solid black color. Try drawing or importing something fun!

#### Lowering the brightness for the Hoodie and Arm Wrap

If you compare the costume with the Alear sample model, you'll see that the white color for the hoodie is quite a bit stronger than Alear's more subdued white color. 

<img alt="image" src="https://github.com/user-attachments/assets/f392a256-79c3-4264-b20d-89270b577998" />

If you wish to turn down the brightness a bit, back in Substance Painter, go to the `UCSSU_Hoodie_Base` layer in the `Hoodie` texture set, and add a `Levels` effect.

<img alt="image" src="https://github.com/user-attachments/assets/97b472c3-dab1-4977-9f3d-a3aadf9ee5ff" />

Your panel will change as the `Levels` effect gets selected.

<img width="336" height="540" alt="image" src="https://github.com/user-attachments/assets/17990ab1-f98f-4949-9263-b58a581c0020" />

Change the dropdown at the bottom to `Lum`:

<img width="331" height="319" alt="image" src="https://github.com/user-attachments/assets/1ace0743-f2a7-46eb-b6d5-cc461f57216c" />

The drag the lower white slider to the left a bit.

<img width="328" height="288" alt="image" src="https://github.com/user-attachments/assets/867a21b1-76a6-4dc7-ab9c-307cd8d98d65" />

<img width="200" alt="image" src="https://github.com/user-attachments/assets/85cc40c9-d1e8-4f71-96e6-c4873c60e7e3" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/85b9604a-baa5-4907-91c4-08510911fd7e" />

Repeat the same for the arm wraps (the Skin texture set). 

<img alt="image" src="https://github.com/user-attachments/assets/651a271f-7b31-48dc-a100-bc3f85d9bdea" />

And export your textures to see the change in Unity. 

<img width="552" height="347" alt="image" src="https://github.com/user-attachments/assets/096c6d57-2deb-4e6c-8350-abc20b583d24" />


### Use Substance Materials to add detail

#### Hoodie
You can try to add a bit more texture to the hoodie. 

It can have a bit of a "wet" look to it when in shadow.

<img width="657" height="955" alt="image" src="https://github.com/user-attachments/assets/a5d562ed-7042-4818-b50a-aa83e1f7aae0" />

Here I added `Fabric Wool Herringbone` (but you can try any other material!)

<img width="654" height="951" alt="image" src="https://github.com/user-attachments/assets/7b11aae3-05af-480d-8ac0-dce6075df9ab" />

And here are the settings I used - just setting the `nrm` with the material, and increasing the tiling size a bit.

<img width="329" height="685" alt="image" src="https://github.com/user-attachments/assets/02744fb6-cc08-4b8e-94c9-d81aa1fa0560" />

#### Leg wraps

Using a mask, you can target the leg wraps (which are in the `Skin` material).

<img alt="image" src="https://github.com/user-attachments/assets/abe50633-91da-4d6f-9011-1dc312d47955" />

And try giving it a bit of a textured look:

<img alt="image" src="https://github.com/user-attachments/assets/57fc9cc2-219a-407b-8dc7-d7a94598fe97" />

### Other notes

#### Why do the textures look funny after exporting them?

If you look at the textures, you might see strange stretching lines like this

<img alt="Boots_Albedo" src="https://github.com/user-attachments/assets/2eee32fe-32d9-404a-b149-7e7699decf8e" />

Or like this
<img alt="Shirt_Normal" src="https://github.com/user-attachments/assets/bb2b699c-e752-41b1-b192-629bae17121f" />

The reason this happens is because of the padding settings in the Export window.

<img width="725" height="136" alt="image" src="https://github.com/user-attachments/assets/233889cb-3428-464f-bf89-072ab388e036" />

You can read more about why this setting is used [here](https://experienceleague.adobe.com/en/docs/substance-3d-painter/using/technical-support/workflow-issues/export-issues/texture-dilation-or-padding). 

For our purposes, it is harmless. 

#### Updating the mesh
If you update the Unity-chan model by adding more parts of the costume, or changing existing parts, you can always reimport the mesh to this project. To do so, you can use a couple of options in the Edit menu.

Either `Reimport mesh`, to reimport the same file,

<img width="260" height="248" alt="image" src="https://github.com/user-attachments/assets/39e35faa-f474-4f43-b6f3-86dff16e71f1" />

or in the `Project configuration`, you can choose a different mesh.

<img width="595" height="139" alt="image" src="https://github.com/user-attachments/assets/c319a7ea-fbed-4fe7-b1c4-e10dfbbfae28" />

If you're choosing a new mesh, it should be the same scale as your original mesh.

#### Material names
If you change or remove any material names in Blender, it will mess up the known texture set list, and while Substance Painter can help you reassign texture sets, this can be tedious.

# Special thanks
Thanks for Bad for being the first to review this guide. Thanks to Redundo to pointing out issues with the instructions.