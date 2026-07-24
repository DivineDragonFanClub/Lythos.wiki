In the Unity-chan Costume Tutorial, we provided textures that were already for use in Engage. This tutorial is a follow-up where we will go over how to prepare textures from other sources for Engage use.

If you're continuing from the previous tutorial, you can continue with your existing Unity project. 

If starting new with this tutorial, follow the Unity projection creation steps, and then download this Unity-chan package, and import it into Unity so you can follow along. 

# Required Programs
1. [Unity](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding).
1. [Blender](https://www.blender.org/download/). This tutorial using Blender 5.0, but should be compatible with future versions as well.

and one of the following for painting your texture

Free options
* [Krita](https://krita.org/)
* [Gimp](https://www.gimp.org/)

Paid options
* [Photoshop](https://www.adobe.com/products/photoshop.html)
* [Substance Painter](http://substance3d.adobe.com/)

# Starting Files
Original `Unity-chan Sunny Side Up!` textures. Note that these are different from the textures in the costume tutorial - they are not processed yet and come straight from the original Sunny Side Up! project.

# Substance Painter

At the end of this tutorial, you will have something that looks like this in your Substance Painter project:

## Downloading Moonling's Shaders

Download Moonling's Substance Painter shaders from [here](https://github.com/VelouriasMoon/FE-Engage-SP).

Press the green Code button, then choose Download ZIP.

<img width="452" height="378" alt="image" src="https://github.com/user-attachments/assets/fa48d852-a243-427c-84f2-8035c77de1c3" />

Then follow the instructions [here](https://github.com/VelouriasMoon/FE-Engage-SP#setup) to get them setup.

## Project setup
Start Substance Painter, then go to `File -> New Project...`, then pick the `FE-Engage-V2` Template.

<img width="295" height="65" alt="image" src="https://github.com/user-attachments/assets/ec2d116f-3423-4580-9c18-9878be25650b" />

<img width="543" height="236" alt="image" src="https://github.com/user-attachments/assets/2564705c-be98-46df-8545-0b2de8e237fd" />

The window should now look like this:

<img width="732" height="783" alt="image" src="https://github.com/user-attachments/assets/5d7a2d41-5c04-429b-bc43-71228cc20653" />

Notice that for `3D mesh`, right now it says _No file selected_.

Click the `Select...` button and choose the Unity-chan FBX that is in your Unity project. (In the tutorial, we put the FBX into Unity on [this step](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#bringing-in-the-unity-chan-fbx-file).

Now the window should look like this: 

<img width="720" height="783" alt="image" src="https://github.com/user-attachments/assets/108b541e-d0ea-4f88-a55c-398a61ab0874" />

Click the `Create` button to continue.

You should see something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/64560566-3017-4945-9b38-f7359c95225e" />

## Bringing in the textures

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

## Applying textures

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

## Adding the needed parts for the material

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

## Saving the project
You can save the project any time with `File -> Save`. 

<img width="271" height="220" alt="image" src="https://github.com/user-attachments/assets/14194b44-7d7d-4582-8314-a6d5ecb80388" />

Name your project something suitable.

## Camera controls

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

## Light control

Hold shift and right click and drag, in either the 2D or 3D view to move the light.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/96e57d0e-fe15-4e31-8f33-991671707830" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/42b84a86-45b0-485c-b5f2-1e3c8aa4bd5e" />

## HoodieZip and metallic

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

## Creating a texture for the shirt

Unity-chan doesn't have any regular textures for the shirt. We can make a simple black shirt for her. 

Select `Shirt` in the Texture Set List, and create a fill layer, but instead of choosing our usual options, click Material mode instead.
