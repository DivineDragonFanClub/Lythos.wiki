In this tutorial, we will fit the `Unity-Chan! Sunny Side Up` costume for use on female characters. 

By the end of the tutorial, we will have the costume in-game as a Cobalt mod.

<img height="500" alt="image" src="https://github.com/user-attachments/assets/d17ba657-2a9b-4902-948e-c864ccc73873" /><img width="282" height="513" alt="image" src="https://github.com/user-attachments/assets/3564ae0d-74bf-4eae-ba8b-e217e11f420c" />

No experience with Blender or Unity is needed before starting this tutorial.

# Requirements for Engage
You should have the latest version of [Cobalt](https://github.com/Raytwo/Cobalt) installed.

You should have a save file where you have access to the accessory shop on the Somniel. If you don't have one, you can find one on Gamebanana.

A dump of the game will be helpful for the XML steps, but isn't required.

# Required Programs

You will need to have these programs installed.

1. [Blender](https://www.blender.org/download/). This tutorial using Blender 5.0, but should be compatible with future versions as well.
1. [Robust Weight Transfer](https://github.com/sentfromspacevr/robust-weight-transfer/releases/), a free Blender plugin. Note that if you have Blender 5.1 or above, you should download `robust-weight-transfer-libigl26.zip`.
1. [Unity](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding).
1. A text editor of your choice OR [Astra](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra).

# Starting Files

1. (Optional) [The finished mod](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Mod/Unity%20Chan%20Sunny%20Side%20Up.zip) if you want to try it out in-game first.
1. This Engage [female base body](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Models/female_base.blend.zip)
1. The Unity-chan costume [FBX](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Models/unitychan.fbx.zip)
1. The Unity-chan costume [textures](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Textures/Textures.zip). 

### Opening the base body file

Open the Engage female base body file by double-clicking on it.

This is what it should look like right after it opens in Blender. 
<img alt="image" src="https://github.com/user-attachments/assets/3c8909b1-12ff-4bb8-83e7-9a4736423fa9" />

### Camera control

You can [orbit](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/navigation.html#orbit) the camera by clicking and holding the middle mouse button, and then moving the mouse.
<img alt="image" src="https://github.com/user-attachments/assets/1e84168b-1807-498a-9204-42fed5a3f756" />

You can [pan](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/navigation.html#pan) the camera by pressing the shift key and then clicking the middle mouse button, and moving the mouse.
<img alt="image" src="https://github.com/user-attachments/assets/3c416a91-bef4-465c-8ff8-9cd1efb05ab3" />

You can [zoom in and out](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/navigation.html#zoom-in-out) by scrolling the mouse wheel.
<img alt="image" src="https://github.com/user-attachments/assets/ff4785a8-5b83-4fcd-90fc-e83393b6edaf" />

In the upper right corner, you should see a few colored circles. This tool is called the [Navigation Gizmo](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html#navigation-gizmo). 

Click on the colored circles with letters on them, to quickly change viewing angles and snap to side and top views. 
<img width="92" height="91" alt="image" src="https://github.com/user-attachments/assets/0dab617c-73af-4768-9b79-19e63dce5a77" />

<img alt="image" src="https://github.com/user-attachments/assets/79f0e7ae-39e9-4d29-b64e-bce046206440" />

### Importing the Unity-chan costume

Drag-and-drop the unity chan FBX you downloaded onto the Blender window.

You should see a dialog box that looks like this. Leave everything set at their defaults. Click `Import FBX`.

<img alt="image" src="https://github.com/user-attachments/assets/3176c26c-0e31-4a9f-ac89-55e719263b58" />

### Hiding objects

You will notice that Unity-chan shows up right on top of the base body. Additionally, a few items are highlighted in the side panel in bright orange. These are the objects in the FBX that we just imported.
<img alt="image" src="https://github.com/user-attachments/assets/85652d75-fe8f-454b-968d-a0a6cadc306d" />

This are a bit messy, so we will start by [hiding](https://docs.blender.org/manual/en/latest/editors/outliner/interface.html#:~:text=Objects-,Hide%20in%20Viewports,-Toggles%20the%20visibility) the Engage base body. Move your mouse over the eye icon next to the base body in the side panel.

<img alt="image" src="https://github.com/user-attachments/assets/10813d0b-5334-460b-aebe-a683677fe2ad" />

Shift-click the button to hide it and everything underneath it.
<img alt="image" src="https://github.com/user-attachments/assets/2eb99106-01d1-4cf6-a6d2-ed54afc2d9e2" />

You will notice that only Unity-chan is left in the viewport. If this is not the case, make sure you shift-clicked the eye next to *uBody_Base0AF_c000*, and not the camera icon.
<img src="https://github.com/user-attachments/assets/63012016-37c0-40cc-8b10-b3035047be3c" />

Click on the little arrow next to `Character1_Reference` 
<img width="183" height="19" alt="image" src="https://github.com/user-attachments/assets/687d6634-49e8-438c-9477-d4dc2b1330be" />

You should see something like this in the side panel. 

<img width="615" height="608" alt="image" src="https://github.com/user-attachments/assets/6bfcd0dd-5d08-4e82-aacd-7bbe4d30d903" />

There are a lot of objects here, but we will be working with the `Shirt` first.

Shift-click on the eye for `Character1_Reference` to hide everything underneath it, then click the eye for just the `Shirt` to unhide it.
<img alt="image" src="https://github.com/user-attachments/assets/9328476c-bf0a-4f56-a5a1-94c793a20d2a" />

Now scroll down in the side panel to the bottom, and click the eye next to `uBody_Base0AF_c000_Skin`.

Your viewport should look like this now, with only `uBody_Base0AF_c000_Skin` and `Shirt` showing.
<img alt="image" src="https://github.com/user-attachments/assets/d39951c6-78ab-4e4d-a937-b9d3d0b61721" />

### On Saving
The [save options](https://docs.blender.org/manual/en/latest/files/blend/open_save.html#saving-files) can be found in the File menu.

Notice that there are a few options here:

<img width="223" height="220" alt="image" src="https://github.com/user-attachments/assets/6ddaa653-72ee-47a5-9ede-be1f529b3b32" />

For now, click `Save as` and give a suitable name like `Unity Chan Costume`.

We won't be calling out saving every time in this tutorial - you should `Save` every now and then. 

If you want to have multiple backups along the way, you can use `Save Incremental` which will automatically save a new project with the next version number, like `Unity Chan Costume1`, `Unity Chan Costume2`, etc.

### Fitting the `Shirt`
#### Moving objects

The `Shirt` isn't a great fit right now. It's a floating over the base body, and is a bit big.

Move your mouse over to the [Navigation Gizmo](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html#navigation-gizmo) the click the green circle until you're looking at the model straight on. It should show -Y. 

<img width="103" height="97" alt="image" src="https://github.com/user-attachments/assets/5d772eea-e64d-43f7-bd2e-3edf3187fc04" />

Now, select the `Shirt` by left clicking on it in the viewport. Notice that is it highlighted in orange, and the object saying `Shirt` is also highlighted in the side panel.

<img alt="image" src="https://github.com/user-attachments/assets/900d2fa6-6bf6-4d71-9aac-93024b641f9c" />

In Blender, we can move objects by pressing the [G key](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/transform/move.html), and then moving the mouse. To remember this, we can think of `G` as standing for "Grab". 

Now, press the `G` key. Notice that the orange highlight is now white. Move your mouse down a bit, so the `Shirt` on the body. 
<img alt="image" src="https://github.com/user-attachments/assets/6aa3f713-bed7-4037-97cd-be9e1433ee6a" />

You might find that it's tricky to move things in a straight line, so press `Z` key while the object is still being moved. You will see a blue line like this.
<img alt="image" src="https://github.com/user-attachments/assets/f7f954ca-6cd5-433d-a300-4517ca06894f" />

If you move the mouse now, the movement will be locked to the Z axis (up and down). This is called [Axis Locking](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/transform/control/axis_locking.html). This allows us to move the `Shirt` while keeping it centered. The same feature is available with the `X` and `Y` keys for the corresponding axes. 

When you get the `Shirt` fitting over her shoulders, click the mouse button to confirm the move. Notice that the highlight is orange again.

If you don't like where you put the `Shirt`, you can use `Ctrl-Z` to undo, or `G` to move it again.

The scene should look something like this now.
<img alt="image" src="https://github.com/user-attachments/assets/20e35992-f400-4a19-8f24-a25fcd6541e8" />

Let's check how well the costume is fitting now. Use the [Navigation Gizmo](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html#navigation-gizmo) and the middle mouse button to check out our work.

While the `Shirt` is in a better position, it is a bit too big right now. 
<img alt="image" src="https://github.com/user-attachments/assets/a7631386-4e5f-432a-8d43-856bcb5d4431" />

#### Scaling objects

In Blender, we can scale objects by pressing the [S key](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/transform/scale.html), and then moving the mouse. To remember this, we can think of S as standing for "Scale". 

With the `Shirt` still selected, press the `S` key and move your mouse. 
<img src="https://github.com/user-attachments/assets/ed946774-4898-4af1-8ea2-502e097557d1" />

You will notice that it is getting smaller, but is also moving around in a strange way. That is because the [origin point](https://docs.blender.org/manual/en/latest/scene_layout/object/origin.html) for this object is somewhere down near the ground. The scale command, by default, scales relative to this point.

If you zoom out a bit with the mouse wheel and keep the `Shirt` selected, you will see an orange dot near the feet. 
<img width="698" height="749" alt="image" src="https://github.com/user-attachments/assets/b7ef0ead-87af-463c-ac72-9330302b8825" />

We can move the origin point to a more sensible place.

Making sure that the `Shirt` is selected, go to the `Object` menu, choose `Set Origin`, and then `Origin to Geometry`.
<img alt="image" src="https://github.com/user-attachments/assets/2cafb823-fdb8-40ae-8b3c-61c7484971f8" />

Notice that the orange dot is now near the center of the `Shirt`.

<img width="198" height="231" alt="image" src="https://github.com/user-attachments/assets/ebabb52e-e7b4-4aea-9ddf-5b7a27b78433" />

Now try using the `S` key again, and scale the `Shirt` to fit better. You can also reposition it with `G` if you need to.

The `Shirt` should look something like this now. Don't worry if the `Shirt` isn't perfectly covering her torso, because the `Hoodie` we'll work on next covers the rest of the upper body. 

<img alt="image" src="https://github.com/user-attachments/assets/52da5a35-6cc8-4a5f-aeda-4638f5cd1060" />

We'll come back to finish adjustments to the `Shirt` later. Save your work before we continue.

### Fitting the `Hoodie`

#### Selecting multiple objects

Use the eye icon and hide the `Shirt`. Then, show the `Hoodie` and the `Zipper`.

<img alt="image" src="https://github.com/user-attachments/assets/779d2493-85a3-4872-b983-a31da45f6cfe" />

We won't be using `HoodieBack` in this tutorial, so make sure not to select it.

The `Hoodie` isn't a great fit right now, as it's just floating over the base body.

Select the `Hoodie`, then use the `G` key to move it into a better place. Remember to click to commit the movement. 
<img alt="image" src="https://github.com/user-attachments/assets/4ec1bdee-4665-480e-a0fb-c87cac9f3c46" />

However, notice that the `Zipper` didn't move along with the `Hoodie`, even though it reality, they should be attached together. Right now, because they are two separate objects, they are not actually related.

Undo the move with `Ctrl-Z`. 

We can shift-click the two objects to move them together at the same time. 

Try this now by first clicking on the `Zipper` in the viewport, and then shift-clicking on the `Hoodie`. They should both be highlighted in orange now.
<img alt="image" src="https://github.com/user-attachments/assets/ee512182-062f-4837-8327-78ab3fd8dfd4" />

Now, use the `G` key to move. The two objects now move together. Remember to use the `G` key, then the `Z` key to constrain the movement, to keep the `Hoodie` moving only up and down.

You should have something like this now:
<img alt="image" src="https://github.com/user-attachments/assets/f609cdf0-8f7a-427b-90ed-5e1e99f7a56a" />

#### Joining objects
Since we will be continuing to work with these two objects, we will join them so that they are one object.

To do that, we select the two items and then [join](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/join.html) them.

Select the `Zipper` first, and then select the `Hoodie`. 

If you're having trouble selecting the Hoodie with shift-click, you can also control-click (not shift-click) on the name of the object in the side panel to select multiple objects. The resulting selection will be the same either way.

If you do not see the items open in the sidepanel, move your mouse over the sidepanel and press the period `.` key.

Notice the colors here: in the viewport, the `Zipper` is darker orange, and the `Hoodie` is lighter orange. In the side panel, the `Hoodie` is the one with the lighter blue rectangle. 

The order in which we select objects can change the results of certain operations, including join. In this case, since `Hoodie` was selected second, the `Zipper` will join into the `Hoodie` object, and `Zipper` itself will disappear.

<img alt="image" src="https://github.com/user-attachments/assets/5bd1d3af-b4d4-474a-ae56-139a0a5240c2" />

Now, join the objects by choosing `Object -> Join`.

<img width="191" height="217" alt="image" src="https://github.com/user-attachments/assets/2ffb530f-d45c-4ca2-b55c-615ff1bdf2e2" />

and we will be left with just the `Hoodie` object.

If you're left with the `Zipper` instead of the `Hoodie` object, undo the join with `Ctrl-Z`, and make sure you first select the `Zipper`, then the `Hoodie`.

You should end up with something like this.
<img alt="image" src="https://github.com/user-attachments/assets/d32f4f4b-6a93-4a16-90ef-612ea6469a4c" />

#### Object and Edit mode

The next few steps will involve familiarizing ourselves with tools used in mesh editing.

Switch to the front view by clicking on the [Navigation Gizmo](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html#navigation-gizmo) as we did before.

<img alt="image" src="https://github.com/user-attachments/assets/3bc3a718-1cef-4156-bda7-c540ac68014b" />

Notice that while the `Hoodie` is overall in a good place, the sides are a bit wide compared to the base body.

We will need to edit the shape of the `Hoodie` to better match the base body.

In the upper left corner, there is a dropdown that looks like this and currently says `Object Mode` in it.
<img width="382" height="153" alt="image" src="https://github.com/user-attachments/assets/a17a8f29-31ea-4cdc-b52f-d28eadcba32e" />

This allows us to select different [modes](https://docs.blender.org/manual/en/latest/editors/3dview/modes.html#object-mode-list) for Blender. 

`Object Mode` is used to manipulate objects as a whole. We've been using this mode so far. 

`Edit Mode` is used to edit the vertices that make up the object.

Make sure that the `Hoodie` is selected, and click on the mode dropdown, then select `Edit Mode`.
<img alt="image" src="https://github.com/user-attachments/assets/be4187b6-3fec-4228-80fe-3f02c4984324" />

The view will look like this now. 

<img alt="image" src="https://github.com/user-attachments/assets/6d366269-8b8d-4ef3-8b19-86fbd2bf570f" />

Notice that a grid and a bunch of dots, called vertices, are now overlaid on the `Hoodie`. If it doesn't look like this, switch back to `Object Mode`, double check that you are selecting the `Hoodie` body before switching to `Edit Mode`. 

Select a vertex like this by moving your mouse over it and clicking it. (It doesn't need to be this precise one, any in the area will be OK for this part.)

<img width="380" height="305" alt="image" src="https://github.com/user-attachments/assets/d9de7eed-fd6a-457c-b9d4-9b6a6356f655" />

The same `G` key we used to move the `Hoodie` as an object, can be used to move the vertices as well. 
Press `G` to start moving. Try moving your mouse in various directions.

Notice that now the shape of the `Hoodie` changes when you move your mouse.
<img alt="image" src="https://github.com/user-attachments/assets/aadee0c7-823b-4eda-8c53-4b9f3a0afd88" />

If you left click, you will place the vertex there, and end the movement. Using `G`, we can adjust the shape of the `Hoodie` mesh to fit the base body better.

However, there are many vertices, and it would take a lot of time to move each one of the individually. 

Undo this change for now.

#### Proportional Editing

In the same bar where the mode dropdown was, there is a tool called (Proportional Editing)[https://docs.blender.org/manual/en/latest/editors/3dview/controls/proportional_editing.html].

<img width="903" height="149" alt="image" src="https://github.com/user-attachments/assets/e08c1221-a030-4fa7-9727-e41c9c38b372" />

Click on it. The button should turn blue, indicating it is active.

<img width="63" height="31" alt="image" src="https://github.com/user-attachments/assets/ae94efd9-5c6d-43f7-b126-14b3b459e855" />

Now, select the a vertex by clicking on it, and move it again with `G`. Scroll your mouse wheel up and down, and you will see a circle changing sizes. This is the sphere of influence for the proportional edit. 

Notice that now when you move the mouse, the selected point and its neighbors are moved. 

Try a few different circle sizes to get a feel for this tool.

<img alt="image" src="https://github.com/user-attachments/assets/a0a4bb3f-0a32-4db8-9afa-a1a0c56c0b7b" />

<img alt="image" src="https://github.com/user-attachments/assets/cdb13b1d-826b-490f-9aa6-d820881e0557" />

Once you find a good placement, click to confirm it. 

You may have something like this:
<img alt="image" src="https://github.com/user-attachments/assets/8f1b6a1f-7cb3-45b7-a5af-ff42a3dbe28b" />

Although we fixed one side of the `Hoodie`, the other side is still sticking out. While we could use the same method we did just above, again, there is a better way. 

Undo any changes you've made so far with Ctrl-Z. (Last time, I promise.)

#### Taking advantage of symmetry

The Unity-chan costume was created in a way that is symmetrical.　We can take advantage of that symmetry while editing.

In the upper right hand corner near the Navigation Gizmo, we can find the mesh symmetry editing options.
<img width="313" height="155" alt="image" src="https://github.com/user-attachments/assets/b22e2825-8f7b-4ae7-b32f-45e445a14e89" />

Turn on `Enable mesh symmetry in the X axis`.

<img width="240" height="72" alt="image" src="https://github.com/user-attachments/assets/723c0a46-dbd7-475a-97dd-58cd2517db5c" />

After you turn it on, the button will turn blue.

<img width="209" height="71" alt="image" src="https://github.com/user-attachments/assets/2504ffde-5167-49bf-9ad3-4c52bd0e324c" />

Now, we can try to adjust the `Hoodie` again. Click on one on the vertices with proportional editing on, and use the `G` key.

You will notice that the opposite side move together now when editing, like a mirror image.
<img alt="image" src="https://github.com/user-attachments/assets/b7b8ce23-f5ae-4e81-8407-55bcf074a36d" />

#### Selecting multiple vertices.

We can continue adjusting the `Hoodie` to fit the base body better.

To help maintain the proportions of the `Hoodie`, you can select multiple vertices at the same time to maintain their shape.

To see what vertex selection tools there are, left click and hold this button in the upper left corner.
<img alt="image" src="https://github.com/user-attachments/assets/08e809ec-fdf6-4272-992b-f5122acf1235" />

Let's choose the `Select Circle` option, and click around the side of the `Hoodie` to select some vertices in this area.

<img alt="image" src="https://github.com/user-attachments/assets/298c2990-9143-4b22-8247-9953ae5060b3" />

Now moving them with `G`, they will stay together and maintain their shape and relative positions to each other.

<img alt="image" src="https://github.com/user-attachments/assets/4f2ab9aa-eb22-48fd-8942-a9a0c2ab5a6e" />

Try to get the sides of your `Hoodie` looking something like this, and we will be ready for the next step.

#### Parenting objects

In Engage, the mesh pieces we have been working on belong under the `meshGP` object. We'll move them with a feature called [Parenting Objects](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/parent.html).

First, make sure you're in `Object Mode`.

Click on the `Hoodie` in either the viewport or the side panel. Then, find the `meshGP` object in the side panel, and control click on it. 

Then, go to `Object -> Parent -> Object` (you may need to scroll up in the menu to see this option). 

You should see this panel pop up in the lower left corner - check `Keep Transform` to make sure the mesh doesn't shift out of place.

<img alt="image" src="https://github.com/user-attachments/assets/fd93379b-6f97-49ef-a686-2eb5881d460b" />

Now, notice in the side panel that the `Hoodie` is now under `meshGP`. Note that the order in which you click the objects matters, so if you get something unexpected, double check what order you clicked them in. 

<img width="601" height="252" alt="image" src="https://github.com/user-attachments/assets/de0d20bc-2641-405f-b316-bdc364697d25" />

Just do this for the `Hoodie` for now, and save your project.

#### X-Ray

Using the [Navigation Gizmo](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html#navigation-gizmo), rotate the viewport so that we are looking at the back of the model.

<img alt="image" src="https://github.com/user-attachments/assets/2e100530-8245-4d8b-8494-454887c75141" />

Notice that the body is sticking out of the `Hoodie` a bit at the bottom, but the body covers the `Hoodie` so we don't see any of the vertices.

We can use the [X-Ray](https://docs.blender.org/manual/en/latest/modeling/meshes/selecting/introduction.html#x-ray) mode to see all the vertices.

You can find it in your top bar here.
<img width="1281" height="130" alt="image" src="https://github.com/user-attachments/assets/ce214fef-f57b-46a5-ab37-0862f769237a" />

If you do not see it, hover your mouse and scroll the mouse wheel until the button comes into view.

Click it, and it should become blue to indicate it is activated.

<img alt="image" src="https://github.com/user-attachments/assets/d9781b6d-2aec-47aa-b512-7aa50cb2b4ae" />

Notice now that we can see all the vertices for the `Hoodie`. 

<img alt="image" src="https://github.com/user-attachments/assets/72c723ad-dd41-439e-ac86-49d304805e49" />

Try clicking on a vertex that is clipping into the body, such as this one.

<img width="317" height="115" alt="image" src="https://github.com/user-attachments/assets/d1a2e6a1-8d2c-4f1a-8329-09265d657b62" />

You may find it hard to tell which vertex is actually selected. Reposition the camera so that you can get a better view.

With an angle such of this one, use the `Select Circle` and select a few of the vertices that are clipping out.

<img alt="image" src="https://github.com/user-attachments/assets/6890ed29-f37c-4474-93bf-4a1eeb5573f7" />

Making sure you have Proportional Editing turned on, use `G` to move the vertices. Constrain the movement to be along the Y axis by pressing the `Y` key while this is hapepning.

<img alt="image" src="https://github.com/user-attachments/assets/5e97fba2-0c5a-49f8-a754-034183d78b2d" />

Now, move them out of the body.

Afterwards, you can turn off X-Ray. 
<img alt="image" src="https://github.com/user-attachments/assets/6c5139cc-c380-4d7d-9a25-617dd9c1921a" />

The `Hoodie` should no longer be clipping into the body. If you wish, you can move a few more vertices around smooth out your changes. 

When you're ready to move on, save, and continue to the next step.

#### Fitting the `Hoodie` and the `Shirt`
Switch back to `Object Mode`. 

Then, turn on the `Shirt` again via the eye in the side panel.

Depending on how you fit your `Shirt` and `Hoodie`, you may notice that the `Shirt` clips out of the `Hoodie` in some places, or the `Shirt` and the `Hoodie` don't properly cover the skin. 

In my case, we can see that from angles, there is some exposed skin from the `Shirt` being incompletely modeled.
<img alt="image" src="https://github.com/user-attachments/assets/6c1e29e1-e18d-4679-af13-4a75d847afed" />

Using the techniques we went over above, get the `Shirt` fitting something like this and to your liking. 

If you want to edit the `Hoodie`, you can switch back to the `Hoodie` to edit that to your liking. 

Remember to use Proportional Editing and the mirror editing option. When moving vertices with `G`, remember that you can use the X, Y, Z to constrain your movements so they are predictable.

If the `Hoodie` is in your way, you can hide it with the eye button temporarily. 

At the end, the `Shirt` and the `Hoodie` should look something like this.

In my case, I edited the `Hoodie` to fit more tightly around her torso.
<img alt="image" src="https://github.com/user-attachments/assets/ba5ed1b1-4e33-4243-99c8-14934d26ba32" />

### Checking how well the costume fits with an animation

By the end of this section, we will be able to play an animation with our costume on the character to check how well it is fitting.

For this tutorial, we included some animations to test with in the base body project. There will be an upcoming guide on how to import animations yourself.

To be able to play the animations, we first need to be able to select the bones for body. We previously hid them, so we'll need to unhide them.

First make sure you're in Object mode. Then click on `uBody_Base0AF_c000` in the side panel, and click the eye icon.
<img alt="image" src="https://github.com/user-attachments/assets/4b04476c-d2dd-44a4-938e-92fe89c18490" />

You should see the bones now, which look like thin pyramids with a sphere on them.
<img alt="image" src="https://github.com/user-attachments/assets/e35f69f0-7913-4c3c-a054-1d06b459feaa" />

Then, click the Data button (it looks like a little green person running). Then in the Pose section, choose `Pose Position`.
<img alt="image" src="https://github.com/user-attachments/assets/64abeb70-3a03-403d-8317-1127ea2412e5" />

Now we need to open the [Action Editor](https://docs.blender.org/manual/en/latest/editors/dope_sheet/modes/action.html) to play our animation.

Depending on the state of your UI, you will need to take different steps to open the editor.

First, check the bottom of your screen for a collapsed section that looks like this:

<img alt="image" src="https://github.com/user-attachments/assets/7888f55a-8c99-489c-a009-c46f420eb856" />

If you see it, you can drag on it to expand it up a bit. If you don't see a section down there, you can make one yourself by right clicking right above the status bar and choosing `Horizontal Split`. 

1. Right click here
<img alt="image" src="https://github.com/user-attachments/assets/ef97d104-cccd-4617-88a9-35805631ebcf" />

2. Choose "Horizontal Split"
<img alt="image" src="https://github.com/user-attachments/assets/5def2002-6ae1-4be4-ac47-d7e26e7a0a7d" />

3. Choose a line to split it at, and you'll see something like this.
<img width="699" height="429" alt="image" src="https://github.com/user-attachments/assets/497d67fc-fd6f-4a4d-bf13-0d35595a547b" />

4. You can put your mouse between the two windows to adjust its size, similar to where you put the mouse in step 1. 

Click the button in the upper left corner of that window, choose `Dope Sheet`, then switch to `Action Editor`.

You can expand the bottom section by putting your mouse between that section and the viewport and dragging up. 

After this, click on this button in the corner, look under the `Animation` section, and choose `Dope Sheet`.

<img width="422" height="342" alt="image" src="https://github.com/user-attachments/assets/b490e927-65a5-45bc-af0a-9e010386a893" />

Then click `Dope Sheet`, and in this menu, choose `Action Editor`.

<img width="389" height="292" alt="image" src="https://github.com/user-attachments/assets/6ae90a6a-42f4-4a07-94f8-97f5edacae1b" />

Finally click the button next to the `+ New` button, and in this dropdown, choose the first item, labelled `uAnim_Drg0AF-Sw1_c000_Attack1`.

<img alt="image" src="https://github.com/user-attachments/assets/20f1405a-9665-45ed-b321-09b0012ea1f2" />

You should see the base body snap into position.
<img alt="image" src="https://github.com/user-attachments/assets/65b14098-9c01-47fc-884d-711b5d27df6d" />

Now, by clicking and dragging the blue line in the Timeline in the action editor, we can see the base body moving.
<img alt="image" src="https://github.com/user-attachments/assets/3ebd3f9b-549d-4b14-a516-3fe0d3196e82" />

However, notice that the costume is not moving with the body - it is just floating in place. 

We need to do a few more things before the clothing pieces will move with the body.

#### How the base body moves

Here's some explanation about how animations work. If you just want to get things working, you can skip ahead to 

First, click on the `uBody_Base0AF_c000_Skin` object, and then the blue wrench. 

<img width="805" height="650" alt="image" src="https://github.com/user-attachments/assets/35c52e5a-3a90-43f5-a9f3-77a4cd4784c0" />

This will show the [modifiers](https://docs.blender.org/manual/en/latest/modeling/modifiers/index.html) currently applied to this object.. 

Notice that there is a modifier here, named `Armature`. It has an icon tha tlooks like a little person.
<img width="24" height="25" alt="image" src="https://github.com/user-attachments/assets/6661a345-5726-435e-8368-5de62cee29d8" />

This modifier has an `Object` property, set to `uBody_Base0AF_c000`. This tells this skin object that it should react to the bones in that object when they move.

Now click on the green triangle with squares. If you don't see this icon, make sure you still have `uBody_Base0AF_c000_Skin` selected.

<img width="807" height="517" alt="image" src="https://github.com/user-attachments/assets/4f968f71-c351-428c-9521-a47720745a9e" />

These are the vertex groups. 

Notice that the if you flip open the bones, you will see the same names as list of names in the vertex group.

<img width="804" height="898" alt="image" src="https://github.com/user-attachments/assets/72ce4a2c-1819-4dae-92d6-67704df3721d" />

Let's visualize these vertex groups.

Making sure that base body `uBody_Base0AF_c000_Skin` is selected, switch to `Weight Paint` mode. 

<img width="405" height="433" alt="image" src="https://github.com/user-attachments/assets/69134b68-bb6d-49f1-ba59-1ad19e259823" />

Now, make sure `c_hip_jnt` is selected in the `Vertex Groups` panel. 
<img alt="image" src="https://github.com/user-attachments/assets/0a5ffa24-179b-4911-a08b-3c2722e2916f" />

Notice how some areas light up in a gradient of colors. These are the vertices that will move with that bone.

Switch back to `Object Mode`, click on the `Hoodie`. On the Vertex Groups page, notice how none of these groups are named anything similar to what the the base body's names were. This is because these were created in reference to Unity-chan's bones, not Engage's bones.

In fact, if we go and check the modifiers for the `Hoodie`,

<img width="805" height="676" alt="image" src="https://github.com/user-attachments/assets/7537e1c2-ffc9-4800-a503-31964118475b" />

we'll find that it's not even using the Engage armature - `Character1_Reference` is Unity-chan's bones.

These two different pieces, the modifier pointing to the right armature, and the right vertex groups, are both required for our costume to move.

#### Assigning the Armature and clearing the existing vertex groups

In `Object Mode`, make sure the `Hoodie` is selected, and the modifier tab is open. There is an armature already, but right now, it's still assigned to the Unity-chan modifier. Click on Object and switch the Object to `uBody_Base0AF_c000`.

<img width="805" height="462" alt="image" src="https://github.com/user-attachments/assets/c071d955-442d-4aea-bae1-31af208ef1f3" />

Then, go to the Data tab, and under `Vertex Groups`, choose `Delete All Groups`. These are the vertex groups for Unity-chan's original rig which are no longer needed.

<img width="804" height="539" alt="image" src="https://github.com/user-attachments/assets/78998dec-0624-4049-a341-71211126ce93" />

Do the same for the `Shirt`.

We now have the armatures set up, but we have no weight painting.

We will reuse the weights that the Engage base body has.

#### Weight transfer

First, we need to set the Engage body back to Rest pose. To do so, click on the bones in Object mode, and in the Running Person tab, choose Rest Position.

<img alt="image" src="https://github.com/user-attachments/assets/c796f6af-4f4e-4068-8dfe-a601173d2509" />

You need to have [Robust Weight Transfer](https://github.com/sentfromspacevr/robust-weight-transfer/releases/) installed for this step. Download the latest release, and drag-and-drop it over Blender. Then, find the SENT tab and click it. If you can't see this side bar, first press the `N` key.
<img width="367" height="614" alt="image" src="https://github.com/user-attachments/assets/efad01af-d859-49a1-8905-0689472bec05" />

then open Robust Weight Transfer. Find the button that says `Install Dependencies` and click it. Then, save your project and restart Blender. Then open up your project to continue here. 

If you see an error message saying `Installation Failed`, make sure you downloaded the right version of Robust Weight Transfer for your version of Blender.

With SENT open:

<img width="249" height="394" alt="image" src="https://github.com/user-attachments/assets/af61a130-b050-4754-b458-ccbb610b325d" />

For the source, choose `uBody_Base0AF_c000`.

<img width="310" height="295" alt="image" src="https://github.com/user-attachments/assets/04dda0d3-88ea-4a32-85f1-4fafdec96e39" />

Then, select the `Hoodie` and click `Transfer Weights`. If this button is grayed out, make sure you are in `Object Mode`, and not `Edit Mode`.

Notice that in the Vertex Groups section, the Hoodie now has bone names from Engage's skeleton.
<img alt="image" src="https://github.com/user-attachments/assets/3c62c7e4-d09a-464e-8e82-398a201e4dc2" />

Do the same for the `Shirt`.

Now, select the bones again and choose `Pose Mode`.

<img src="https://github.com/user-attachments/assets/86ea1bea-bc0e-4676-9066-4a9fc7ae52e8" />

The costume now moves with the body as you scrub through the timeline.
<img alt="image" src="https://github.com/user-attachments/assets/d13036d6-7f80-4ff3-b3bd-5aaa181f5b96" />

You can click this button and try out how other animations look. There may be some clipping, but this is a good start.

<img alt="image" src="https://github.com/user-attachments/assets/3a5b7565-4575-41dd-bc56-40549b51a2fe" />

<img alt="image" src="https://github.com/user-attachments/assets/2bb74d8d-4c1b-46bb-a77b-46f259be9070" />

With the `Hoodie` selected, go to `Weight Paint Mode`, and notice that the `Hoodie` now has weight painting with the Engage bones.
<img alt="image" src="https://github.com/user-attachments/assets/5fbf8f39-5c73-4722-b2c5-4973940e0803" />

Before we move on to testing in game, let's get the costume in a decent shape by finishing off with the `Shorts`. Take a save before we continue.

### Fitting the `Shorts`

#### Rip tool

Now, let's work on fitting the `Shorts`. 

Hide everything except the `LowerBody` for now. 

To quickly hide everything, use the shortcut `Shift-H`.

Then, find the `LowerBody` object in the side panel, and select it. Then click its eye.

You should see something like this.
<img alt="image" src="https://github.com/user-attachments/assets/5076e245-1637-4769-aa09-e204c8cbd347" />

Make sure the `LowerBody` is selected, then switch to `Edit Mode`.

Notice that the `LowerBody` itself has skin from the Unity-chan costume itself. 

Orbit the camera around a bit. Conveniently for us, a ring of vertices that just so happens to define the boundary between the `Shorts` and the thighs.

<img width="473" height="122" alt="image" src="https://github.com/user-attachments/assets/b490e715-83cc-427d-b21e-979b871fe5bd" />

We will cut out the `Shorts` for use in our costume. Since we have an Engage base skin already, we don't need the original Unity-chan leg skin parts.

Turn on X-Ray mode so we can get a better view of what's going on.

We will use the [Select Loops](https://docs.blender.org/manual/en/latest/modeling/meshes/selecting/loops.html) feature. 

Alt-click on an edge which is the visual boundary between the `Shorts` and the leg. 
This selects the ring that forms the leg `Shorts`.

<img alt="image" src="https://github.com/user-attachments/assets/28828668-c983-429e-af82-e5cc5d661f9e" />

Ensure Proportional Scaling is off, and then use `G` to check that you've selected this correctly. Try moving it up a bit at an angle. If your selection doesn't move like this, make sure that you did not deselect the ring. Use the Esc key to cancel this move.

<img alt="image" src="https://github.com/user-attachments/assets/ea8641ab-e440-4e5b-a24f-c2c9218da2e0" />

Notice that there's some "smearing"; we can see a bit of a blend of the `Shorts` color and the skin color when moving. This is because the `Shorts` are still connected to the thighs. 

To separate the `Shorts` from the thighs, we can use the [Rip Vertices](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/vertex/rip_vertices.html) command.

With the ring around the leg still selected, go to Vertex -> Rip Vertices. Then, hit enter twice in a row.
<img alt="image" src="https://github.com/user-attachments/assets/cde17b63-19cb-41b3-acdb-b98003f5bbe4" />

Using G now, try moving the selected ring again. You'll notice that the `Shorts` and the skin are no longer joined.
<img alt="image" src="https://github.com/user-attachments/assets/14cd2c97-f7a0-40f7-b86c-7057e2a69c5f" />

Even if we have mirror editing on, we still need to do this again to the other short leg. So, repeat the above process with the other leg.

<img alt="image" src="https://github.com/user-attachments/assets/5f735229-71ca-4381-972d-be6346ffc820" />

#### Separate

With that done, we will now separate the `Shorts` section into its own object, like how the Hoodie and Shirt were separate.

Press A twice quickly in a row to deselect everything. 

Then, click on a vertex that's on the `Shorts`, and go to Select -> Select Linked -> Linked. This triggers the [Select Linked](https://docs.blender.org/manual/en/latest/modeling/meshes/selecting/linked.html) tool.

<img width="834" height="454" alt="image" src="https://github.com/user-attachments/assets/e81b312b-d68d-4705-ab61-b80cc530d555" />

You should see the `Shorts` vertices selected and nothing else. If you see the `Shorts` and a leg or two selected, makes sure you've ripped the boundary between the `Shorts` and the leg correctly.

<img alt="image" src="https://github.com/user-attachments/assets/2f675c20-dcf5-4ccb-b270-728460eb5d22" />

Now we need to [separate](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/mesh/separate.html) the selected parts out. To do so, with the Shorts still selected, go to Mesh -> Separate -> Selection, and choose it.

<img alt="image" src="https://github.com/user-attachments/assets/6b7b60ae-201d-4689-90f9-6c5c38417072" />

Notice that we now have `LowerBody` and `LowerBody`.001 objects in the outliner.

<img alt="image" src="https://github.com/user-attachments/assets/9456df7c-bb01-4ede-9f4a-e4cb358b9723" />

Switch to Object mode, and click on `LowerBody`.001. Double click on it and rename it to Shorts, then press Enter to confirm.

<img alt="image" src="https://github.com/user-attachments/assets/1ca964ac-35f9-4ea2-917e-40eaeb92dcd3" />

<img alt="image" src="https://github.com/user-attachments/assets/f12eb03a-feba-4a87-bc15-4c8301a58d50" />

Hide the old `LowerBody` for now. Using the techniques we discussed above, we will modifiy the `Shorts` so that they fit right.

#### Fixing mirroring problems with Symmetrize

Using the eye button, turn on the various parts of the costume that we previously hid, along with the Engage skin.

Change the bones back to Rest position.

Your window should look something like this now.

<img alt="image" src="https://github.com/user-attachments/assets/cf4a9be0-3f6c-4301-b905-7fbed00e45d3" />

Notice that there is some clipping out of the Hoodie. Hide the `Hoodie` and orbit the camera behind the model.

<img alt="image" src="https://github.com/user-attachments/assets/7be6a5af-15f0-4f62-99eb-f8ce64e5c92c" />

You'll notice that it doesn't quite fit right yet. 

Turn on the Mirror editing X symmetry, and try to edit the `Shorts`.

Notice that it isn't quite editing symmetrically. 

<img alt="image" src="https://github.com/user-attachments/assets/437b29e8-be23-4e06-ad1a-8af901cacf18" />

This is because the `Shorts` are just slightly off such that we can't use this tool. Luckily, the two sides are pretty close in shape, we can use the [Symmetrize](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/mesh/symmetrize.html) tool to help fix this.

Use the `A` key to select all of the vertices in the `Shorts`, then choose Mesh -> Symmetrize

<img alt="image" src="https://github.com/user-attachments/assets/b0ece9fe-eee8-412a-950f-e0d347d07f6d" />

Now, when we edit, the edits will be applied to both sides.

Using the techniques we went over above, make the pants fit better.

You may find proportional editing and X-Ray helpful for this task. Make sure to show the `Hoodie` every now and then to make sure the `Shorts` aren't clipping out. If necessary, you may adjust the Hoodie a bit so that the `Shorts` don't clip out.

<img alt="image" src="https://github.com/user-attachments/assets/9148442c-5182-4aed-afe2-93b6411be095" />

After you get the `Shorts` in a decent shape, update its armature modifier, delete its existing vertex groups, and do a weight transfer as we did before.

Don't worry too much if the `Shorts` look a little weird in the animations. It will be mostly covered by the `Hoodie` anyway.
<img src="https://github.com/user-attachments/assets/c1cb703e-175e-4968-b734-80dfd9984a52" />

You should have something that looks like this with the `Shirt`, `Hoodie`, and pants. 

<img alt="image" src="https://github.com/user-attachments/assets/b00fbd65-cc77-4971-9eaf-6a97984159fc" />

While there are still parts of the costume we haven't fitted yet, this is enough for now and we should check how the costume looks in game.

We will be preparing our costume to try in the game in the next step. Save your project.

### Getting ready to export to Unity
Now, we'll do a few cleanup tasks to get the model ready for use in Unity.

#### Parenting the other costume pieces to meshGP.

First, make sure you're in `Object Mode`.

Like you did with the `Hoodie`, we need to parent `Shirt` and the `Shorts`.

Click on the `Shirt` in either the viewport or the side panel. Then, find the `meshGP` object in the side panel, and control click on it. 

Then, go to `Object -> Parent -> Object` (you may need to scroll up in the menu to see this option). 

Notice in the side panel that the `Hoodie` is now under `meshGP`. Remember that the order in which you click the objects matters, so if you get something unexpected, double check what order you clicked them in. 

Repeat the same for the `Shorts`.

At the end, you should have a hierarchy that looks like this. 
<img width="735" height="211" alt="image" src="https://github.com/user-attachments/assets/dae95b7a-5f49-482e-8a05-3727631c3707" />

#### Applying the transformations

Throughout the project, we've scaled, moved, and rotated objects to get them to fit. 

Engage shading and physics work the best when things have default Transform values. We will need to [Apply](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html) our tranformations.

Click on the `Hoodie`, and then twirl open this menu on the side of the viewport. Notice that the values for location are not all `0`, and the scale is `0.010` for all the axes. 

<img alt="image" src="https://github.com/user-attachments/assets/0cdd3f2a-5570-437e-9143-322e616642dc" />

Now, go to `Object -> Apply -> All Transforms`.

<img alt="image" src="https://github.com/user-attachments/assets/c3020ad0-b7e6-4045-80ab-e2549f272cee" />

Observe now that the location and rotation values are zeroed out, and the scale is all `1.000` across the board. (It's expected that the Dimensions are not zero here.)

<img alt="image" src="https://github.com/user-attachments/assets/bb1761fd-f2cf-421c-9a8d-6af69e78b7e2" />

Do the same for the `Shirt` and `Shorts` we have been working on. 

You can safely apply transformations for all of the pieces under `meshGP`, but do not apply the Transforms for the `uBody_Base0AF_c000` object.

It must have an X Rotation of `90` to work properly in the Unity project.

<img width="979" height="464" alt="image" src="https://github.com/user-attachments/assets/435baa64-e542-4023-9186-62fad5d860ce" />

#### Exporting the costume

Recall how we brought in the Unity-chan costume from the FBX file. Now we will be exporting an FBX file for use in Unity.

First, hide all the objects that aren't in the `Body_Base0AF_c000` object. Double check that everything underneath it, including the bones, are visible. Also, set the bones back to Rest position.

You should see something like this now:
<img alt="image" src="https://github.com/user-attachments/assets/849bd2d6-0430-4bd0-bda7-3a7171e7a7c6" />

Then, go to File -> Export -> FBX

<img width="492" height="489" alt="image" src="https://github.com/user-attachments/assets/cfbadb9f-c691-4405-8432-669754fe9b2d" />

Under Include, choose `Visible Objects`.

For scale, type in `0.01`.

Make sure animation is not checked.

Your settings should look like this:

<img width="282" height="656" alt="image" src="https://github.com/user-attachments/assets/162f22de-1a5d-4cae-9005-ee11ea5994d8" />

Choose a place to save this file, then click export the FBX.

### Textures
Although Unity-chan comes with textures, they need to be prepared into a format for use with Engage.

You can download the prepared textures [here](https://github.com/DivineDragonFanClub/Lythos/raw/refs/heads/master/unity-chan-tutorial-resources/Textures/Textures.zip).

There is another tutorial on how to create these yourself [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Textures-Tutorial). We recommend trying out after finishing this tutorial!

### Setting up the costume in Unity

If you haven't already, set up Unity by following this [guide](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding). 

The Engage modding [template](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding#installing-the-template) is also required.

#### Making a fresh project

Open the `Unity Hub` program.

Click the blue `+ New Project Button` in the upper right corner.

<img width="449" height="98" alt="image" src="https://github.com/user-attachments/assets/215794e9-5565-4ead-9cd9-9ba0f807e451" />

Then, choose the `Engage Mod (Cobalt)`.

<img width="440" height="459" alt="image" src="https://github.com/user-attachments/assets/c7212f30-acfb-4801-aa9c-a14623465756" />

If you don't see this option, make sure you've installed the project template, and completely quit the `Unity Hub` once after doing do.

In the right side panel, choose any `Unity organization` that you're part of, and give the project a suitable name. 

<img width="352" height="560" alt="image" src="https://github.com/user-attachments/assets/45dbf426-95e2-4388-bba4-f2637caa7728" />

Then click `+ Create Project`.

This make take a few moments. You should see some loading dialogs show up as Unity opens up and prepares your project.

Once Unity is done, you should see something like this:

<img alt="image" src="https://github.com/user-attachments/assets/06e45ada-b083-4ae6-8b04-5f6489e0066a" />

This is the sample scene. Notice that there is an Alear model in this `SampleScene`.

#### Camera controls
You can make the camera look around by holding the right mouse button and dragging. 

While still holding the right mouse button, you can move the camera in space by using the WASD keys. 

You can pan the camera by holding down the middle mouse button and moving the mouse.

And finally, you can zoom in and out by scrolling your mouse wheel.

Try moving the camera to better frame Alear.

<img width="889" height="384" alt="image" src="https://github.com/user-attachments/assets/d8f31e19-fed8-4e05-95a2-a6d3bd1c7c7b" />

You can also automatically frame Alear. Click on her in the scene view, then press the `F` key.

Notice that clicking her also opens up something in the left Hierarchy view.

<img width="893" height="387" alt="image" src="https://github.com/user-attachments/assets/6803c692-7bf0-4e0e-8c88-026105f93b25" />

#### The Hierarchy Panel
Similar to Blender, we can open up these objects to see what's under them.

Click on the triangle next to `uBody_Drg0AF_c051` to twirl it open.

<img alt="image" src="https://github.com/user-attachments/assets/b05fcbe8-4499-4284-b106-3a5685df7025" />

Then, twirl open `meshGP`.

<img src="https://github.com/user-attachments/assets/e63bf386-33c3-4a00-863e-a9942b82c90e" />

Click on `Drg0AF_c051_Dress` and notice that Alear's clothes are now highlighted orange in the scene, and the right Inspector panel also changes. Try clicking on a few other things in the Hierarchy window to see how they change. 

<img alt="image" src="https://github.com/user-attachments/assets/2bb43ac3-25e6-422d-8ad8-cb6f081d4bb9" />

You can make the inspector panel wider by putting your mouse at the edge of the panel and dragging outwards.

The items that show up are components that the objects have. We will be using the Inspector to set various properties for our Unity-chan costume.

#### Bringing in the Unity-chan FBX file
In your operating system, open up the folder where you exported the Unity-chan costume FBX file. 

Drag and drop it into the Assets area. This will put it in the `Assets` folder. 

Note that Unity makes a copy of this FBX file for the project - your exported FBX file will still be where it was at previously.

After the copy, you will see something like this. In my case, my FBX was named `unity_chan_costume`, so that's the name it has taken here.

<img alt="image" src="https://github.com/user-attachments/assets/2c1e8195-b560-4b2b-904d-355780c6cc3a" />

Now, click and drag this FBX into the Hierarchy in a blank area.

You should end up with something like this 

<img alt="image" src="https://github.com/user-attachments/assets/3b9a4788-97c4-4d56-af29-5f436d5145f3" />

It's expected that your costume will be a little shorter than Alear, but if it's huge or a miniature, make sure you exported it from Blender with a `0.01` scale.

If your model looks like this or is otherwise rotated, make sure you didn't apply the Transform on the the `uBody_Base0AF_c000` object. It must have an X Rotation of `90` in Unity to work properly in the Unity project when it's being exported.

<img width="126" height="128" alt="image" src="https://github.com/user-attachments/assets/d0119aa8-46a1-4120-bec9-fcc5eb590f99" />

Now, click on the red arrow and drag to the right a bit to move the Unity-chan model.

<img alt="image" src="https://github.com/user-attachments/assets/d0957b2d-ed4a-4404-b454-99cbf3d07168" />

T costume looks grey right now. This is because we haven't set up the materials for it yet.

#### Material Setup

Select the Unity-chan object in the Hierarchy and twirl things open until you see `meshGP` and the costume pieces we put together.

Click on `Hoodie` first. Scroll down until you see `Hoodie Zip (Material)` and `Hoodie (Material)`.

<img alt="image" src="https://github.com/user-attachments/assets/66631dab-e330-4fd5-b7e9-2632fee45d08" />

Notice that it's using the `Universal Render Pipeline/Lit `shader.

When importing an FBX, Unity sets it to use Unity default shaders. We'll need to use the Engage shaders. Let's check what Alear is using.

Click on Alear's `Drg0AF_c051_Dress` in the Hierarchy and scroll down to see its Material.
<img alt="image" src="https://github.com/user-attachments/assets/775b08b7-a3ad-4196-8014-6381260f634d" />

Notice that the Material is using the `CustomRP/Chara/CharaStandard` shader.

Select Unity-chan's Hoodie again, and for Hoodie Zip, click the Shader dropdown.

<img width="409" height="326" alt="image" src="https://github.com/user-attachments/assets/a1dfd3dc-cb14-41ef-b8dd-210ab76c28c8" />

Type `CharaStandard` in the search box.

Don't worry if it shows that there's a compile error - that can happen for older versions of the template. Click to select it.

<img width="413" height="321" alt="image" src="https://github.com/user-attachments/assets/6d4134fb-2127-4ad5-a6f9-bae2744cd64f" />

Now do the same for the other `Hoodie` material.

Check the scene view and notice that it already looks a bit different than before.

<img alt="image" src="https://github.com/user-attachments/assets/4843b957-e2fe-4a15-b1cf-62e6b68fe119" />

Do the same Shader changes for the `Shirt` and `Shorts`.

Now, do the same for `uBody_Base0AF_c000_Skin`. After you're done, click on a blank space in the Scene View, and then click on the Skin again to refresh its inspector. Twirl open the material settings if it isn't open, and choose the `Skin` preset.

<img width="413" height="234" alt="image" src="https://github.com/user-attachments/assets/ec01e0a7-a60e-4ab4-8c50-4b1ba914aeb6" />

#### Wait, where did these Material names come from?

Back in Blender, select the `Hoodie`, then click on the Materials icon, which looks liked a red checked ball.

<img width="804" height="585" alt="image" src="https://github.com/user-attachments/assets/7682206b-4054-4a0d-b550-ed832baca80c" />

Notice that `Hoodie` and `HoodieZip` are the materials here. You can check what the other objects are using for their materials as well.

#### Applying the textures

In the Project view, in the Assets folder, right click and choose `Create -> Folder`. Name it `Textures`.

<img width="759" height="279" alt="image" src="https://github.com/user-attachments/assets/cca94e0d-16f8-4f61-b0d7-49a1685c5f57" />

In your operating system, locate the Unity-chan texture files, and drag and drop them into the `Textures` folder. 

<img width="760" height="274" alt="image" src="https://github.com/user-attachments/assets/acdc63f4-bbf2-4290-bb12-8c4231331f19" />

Now, select the `Hoodie` object, and scroll down to the `Hoodie` material.

First, let's clear the default grey color that Unity gave this material.

Under `Primary Maps`, click on the grey rectangle that has an eyedropper, next to Albedo.

<img width="402" height="149" alt="image" src="https://github.com/user-attachments/assets/ca1bf3c1-7322-44ee-9d37-59e918b081f3" />

Choose the maximally white color.

<img width="232" height="504" alt="image" src="https://github.com/user-attachments/assets/adbb91dd-eec6-463c-a946-b9ae9ea0cc4f" />

Now, drag and drop `Hoodie_Albedo` into the square next to Albedo.

You should now see something like this in your Scene View now.
<img alt="image" src="https://github.com/user-attachments/assets/e618b592-9812-4ebb-aea1-5e0cc324cc5d" />

Do the same for the `Multi Map` and the `Normal Map`, putting their corresponding `Hoodie` textures in the right slots.
<img width="411" height="268" alt="image" src="https://github.com/user-attachments/assets/fd3b2809-a878-4e5e-8e85-9b371c4b167b" />

Notice that even after doing so, the `Hoodie` doesn't seem to have the same shadowing as Alear does in the Scene View.

<img width="461" height="343" alt="image" src="https://github.com/user-attachments/assets/46709429-1906-48dc-a2b7-f036863e51e8" />

For the proper shading effect, we need to apply the `Ramp` textures.

Click on Alear's `Drg0AF_c051_Dress` again, and scroll to the `Mt Dress` material and note the two `Ramp` slots. If you don't see anything in the slots, make sure you didn't scroll too far into the `Mt Reverse` material section.

<img width="409" height="334" alt="image" src="https://github.com/user-attachments/assets/b4e875fc-adc3-4393-9142-310267500117" />

Click on the little circle next to the `Toon Ramp` texture preview to see what it is called. It is called `Gradients Dress`.

<img width="581" height="425" alt="image" src="https://github.com/user-attachments/assets/8b714009-4f00-40ed-b65b-25dbd1e68140" />

Do the same for the metal ramp. It is called `Gradients Metal`.

<img width="581" height="418" alt="image" src="https://github.com/user-attachments/assets/f688e67e-6438-46f6-b2d2-c4b4441039ca" />

Now that we know their names, click on the `Hoodie`, and scroll to the `Hoodie` material.

Click the little circle for the Toon Ramp, and type in `Gradients Dress` and select it.

You should see a change immediately for the `Hoodie` in the Scene view.

<img alt="image" src="https://github.com/user-attachments/assets/bce8bcd1-f739-4844-87c9-dd414186015f" />

Do the same for the Toon Ramp Metal. You won't notice any changes since the Hoodie doesn't have and metal, but it's still good practice to set the texture here.

Now, repeat all the same steps as above for the `Hoodie Zip` material on the `Hoodie`.
<img width="403" height="357" alt="image" src="https://github.com/user-attachments/assets/3183df5d-0e4a-4adc-9392-edf170909975" />

Click on the `Directional Light` in the Hierarchy, and find the Transform section in the Inspector. 
<img alt="image" src="https://github.com/user-attachments/assets/cacdea76-40fa-4dea-aeea-019ea8568221" />

Hover your mouse over the white X for Rotation. Drag it around a bit to move the light. Your zipper should glean as the light changes, as if it's metal.

<img alt="image" src="https://github.com/user-attachments/assets/189321a0-8b99-44cb-9127-081ccadea1bf" />

Reset the X rotation back to 50 after you're done.

#### The other clothing Materials

Now, change the materials similarly for the `Shirt` and the `Shorts`, setting the Albedo to pure white, filling the texture slots, and selecting the toon ramps. 

For the `Shorts`, note that the material it uses is called `Skin`, so give it the `Skin` textures. Be careful not to use `MtSkin` here.

<img width="408" height="347" alt="image" src="https://github.com/user-attachments/assets/933a36a1-e206-44be-b3ff-eda41f056a3c" />

<img width="409" height="345" alt="image" src="https://github.com/user-attachments/assets/6e631671-cf6a-4946-bc82-651ca4d37cf1" />

#### MtSkin

`MtSkin` has a few different settings compared to clothing pieces. The `Rim Light` settings are different, the Albedo isn't white, and it also uses a different Toon Ramp, among other things. 

There's too many things to set individually, so we'll take a shortcut, and copy Alear's `Drg0AF_c051_Skin` `Mt Skin` material settings onto `uBody_Base0AF_c000_Skin`'s skin material.
 
First, select `Drg0AF_c051_Skin` and scroll to `Mt Skin`.

Click the three little dots in the corner of the `Material`, and choose `Copy Material Properties`.

<img width="411" height="334" alt="image" src="https://github.com/user-attachments/assets/845f925c-bf43-4439-bd0a-8351830e7f9f" />

Now, select Unity-chan's skin, and choose `Paste Material Properties`.

<img width="408" height="337" alt="image" src="https://github.com/user-attachments/assets/25fde227-37f5-457e-8e41-4c729617d3ad" />

This is already looking better, but there's some shading where Alear's clothing usually covers her legs.
<img alt="image" src="https://github.com/user-attachments/assets/781a2883-5a74-45fe-a4db-2ce9153cef4c" />

To fix this, let's change the textures to the ones in the `Textures` folder, which is a set of community-created skin textures without any sort of extra shading.

Click on the little circle next to `Albedo`, and choose `MtSkin_Albedo`
<img width="581" height="152" alt="image" src="https://github.com/user-attachments/assets/aff8a14d-d5cb-44b8-b3df-74597ccceb4b" />

Do the same for the Multi Map and Normal Map.

You should end up with something that looks like this.

<img alt="image" src="https://github.com/user-attachments/assets/a3142a38-e871-4129-971b-3f557e10e230" />

Now, we are done with the material settings. 

#### Update When Offscreen

Select `Hoodie`, and under `Skinned Mesh Renderer`, Find the `Update When Offscreen` option.

Check it so it's on.

<img width="411" height="374" alt="image" src="https://github.com/user-attachments/assets/dd68f046-f0ac-4361-9d9f-94a43ce0e6a0" />

Without this step, sometimes the costume may become invisible in-game.

Do the same for the rest of the objects under Unity-chan's `meshGP`.

If you shift-select multiple objects, you can set this property for all of them at the same time. <img alt="image" src="https://github.com/user-attachments/assets/8ba4ef0f-710b-426c-8d33-03c8b74163cf" />

#### Making a folder for the costume

We will now prepare the Unity-chan costume for use in Engage.

First we will inspect how Alear is set up.

In the Project window, twirl open folders until you can see `Assets/Share/Addressables/Unit/Model/uBody/Drg0AF/c051/Prefabs`. This folder structure is the path where the game expects its models to be.

<img width="811" height="335" alt="image" src="https://github.com/user-attachments/assets/795b9625-218e-4c87-824b-ee803bed8b99" />

If you click on the Alear body in this folder, you will the Inspector update to show information about this Prefab Asset.

<img alt="image" src="https://github.com/user-attachments/assets/b78ba3e6-0332-4958-90f2-705708fe2ae5" />

If you double click it, you will enter a special view where the background becomes dark blue, and only this prefab is visible. 

Prefabs exist separately from scenes, and we will make a Prefab Asset for Unity-chan that will be the actual costume.

<img alt="image" src="https://github.com/user-attachments/assets/9d795648-fd87-4990-b1ec-e7ee63d65b53" />

To exit this view, click the back arrow `<` in the Hierarchy window.

<img width="293" height="85" alt="image" src="https://github.com/user-attachments/assets/7c9c259b-de71-4a70-a9d9-847efd378271" />

First, we will make a similar folder structure for our Unity-chan costume by mimicking what `Drg0AF` has.

Start by making a new folder under `uBody`. You can right-click in the empty area next to `Drg0AF` and choose Create -> Folder.

<img alt="image" src="https://github.com/user-attachments/assets/fa1cea3e-c221-4b56-a50d-06e2c445c790" />

Name this folder `Unity0AF`.

Then, make a folder named `c000`, and under that, `Prefabs`. Note that you don't need to make a `Model` folder.

The full resulting path for this folder will be `Assets/Share/Addressables/Unit/Model/uBody/Unity0AF/c000/Prefabs`

You hierarchy should look like this now:

<img width="156" height="198" alt="image" src="https://github.com/user-attachments/assets/f0d90fbf-400c-49d6-8bd3-4546c1aa3812" />

If you mistyped a name, you can right-click on a folder and choose Rename to rename it.

#### Creating a prefab by dragging an object

Now, drag in your Unity-chan costume from the Hierarchy window into the Prefabs folder. When asked what you want to make, choose `Original Prefab`. 
<img alt="image" src="https://github.com/user-attachments/assets/334adeb8-ff72-4926-8a8f-bf77d4e33c23" />

Notice that this prefab took the name of the object from the scene.

<img alt="image" src="https://github.com/user-attachments/assets/5a4dc3f8-3080-41a7-8077-8d8ded9f7079" />

Now, right-click on this prefab, and rename this prefab to be `uBody_Unity0AF_c000`. The name may look cut off, but once you press `Enter`, the new name will be reflected in the inspector.

<img width="100" height="101" alt="image" src="https://github.com/user-attachments/assets/2c351c75-ef0a-4791-a975-056b4718a863" />

#### Setting the addressable path
Now, we need to make this prefab something the game can load.

In the upper right corner, of the inspector, there is a box named Addressable. 

<img width="411" height="100" alt="image" src="https://github.com/user-attachments/assets/e1b703f2-f88f-42a7-a467-0ac52c1ec765" />

Check the box. This will give the Prefab Asset a path based on the folder structure we have constructed. 

Next, we will update it to match the expected format for Engage.

Go to the toolbar and find the `Divine Dragon` menu, then choose `Fix Addressable Names Tool`.

<img width="289" height="207" alt="image" src="https://github.com/user-attachments/assets/38efd262-f241-4eb9-aacf-41441007accf" />

Once the window opens, click the button that says `Fix Addressable Names`. 
<img alt="image" src="https://github.com/user-attachments/assets/a3d8f549-9253-48d7-9e92-58f99f484ea1" />

You will see a result that looks like this
<img alt="image" src="https://github.com/user-attachments/assets/790cc658-a5a7-45ee-8663-21b62397214f" />

The Prefab now has the right path.

You can close the `Fix Addressable Names Tool` now.

#### Building the mod

We now need to output the costume as a bundle that Engage can use.

Next, go to the `Divine Dragon` menu again, and choose `Divine Dragon Window`.

<img width="268" height="210" alt="image" src="https://github.com/user-attachments/assets/e93e2e65-4431-4373-b8c2-d904376ca6f5" />

You should see a window that looks like this.

<img width="671" height="543" alt="image" src="https://github.com/user-attachments/assets/748c6bef-419b-41ac-831e-c4e410bb846e" />

Follow the instructions and set an sdcard path. I'll be using Ryujinx.

For the mod path, what is expected here is a folder that holds an Engage mod. You can make a new folder in your `engage/mods` folder called `Unity Chan Costume`. Then click "Browse for mod path" and choose this new folder.

In my case, I have something like this after the above steps:
<img width="671" height="543" alt="image" src="https://github.com/user-attachments/assets/24bc9844-6c14-45a8-83b0-75e39aba8aa5" />

Check the `Open output folder after build` checkbox. And then finally, click the `Build` button.
<img width="558" height="90" alt="image" src="https://github.com/user-attachments/assets/5bd0369c-c874-407f-8de2-0bcab9596feb" />

You will likely see a popup that says you have unsaved scenes. Click `Save and Continue` here. 
<img alt="image" src="https://github.com/user-attachments/assets/3fb1b1ea-04b7-44e7-b757-e3e51fd5b429" />

You should see a funny dialogue after that, showing

<img width="469" height="126" alt="image" src="https://github.com/user-attachments/assets/94508ba0-257a-44ef-a000-665becff6fc4" />

This step may take a while so wait a bit.

Finally, you should see a message showing that the build was successful. 

<img width="671" height="543" alt="image" src="https://github.com/user-attachments/assets/2677a9fa-8ea2-4498-8c36-af12dbff8496" />

Also, a folder showing "Switch" will pop up. 

<img width="328" height="211" alt="image" src="https://github.com/user-attachments/assets/761aaafa-2e0c-4ff5-b357-c45adfc644ba" />

If you keep clicking deeper into the nested folders, eventually, you should see your Unity-chan bundle.

<img width="208" height="184" alt="image" src="https://github.com/user-attachments/assets/f3a86a77-d1fb-4659-a405-b0e31853f336" />

We are done with Unity for now, and now we need to make the XML files to make the costume available in the accessory shop.

For this part, you can proceed with either a text editor (the next section) or jump to the [Astra](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#creating-the-needed-msbt-and-xml-files-astra) section.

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

Make sure to save your changes.

### Creating the needed MSBT and XML files (Astra)

For this version of the tutorial, we will be editing these files directly in Astra. If you have already set up the files manually, you may skip to [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#expected-mod-file-layout).

You will need a dump of romfs and Astra set up. This tutorial will not cover setting up a Cobalt project through Astra.

#### Creating the Accessory
Create your project and open the `Accessory` tab. Click on the `...` icon left of the search bar and select `Add New Item`.

<img width="845" height="459" alt="Screenshot 2026-08-02 170503" src="https://github.com/user-attachments/assets/04e6b842-c73a-40ce-a3c0-a936eec87ad7" />

This will pull up a text box asking for the ID of the Accessory, enter `AID_UnityChanSunnySideUp`.

<img width="845" height="459" alt="Screenshot 2026-08-02 170828" src="https://github.com/user-attachments/assets/6d3bf65c-28f2-46e0-ae75-f4b2a2967e00" />

### Creating the Accessory: Name

Once the AID is added select it in the list and set the `Name` field to `MAID_UnityChanSunnySideUp` and the `Help` field to `MAID_H_UnityChanSunnySideUp`.

Under each field, there should be a larger box where you can enter the text. In the name text box, type in "Unity Chan Sunny Side Up". Under the help text box type in "A tutorial costume.".

<img width="845" height="459" alt="Screenshot 2026-08-02 171120" src="https://github.com/user-attachments/assets/67147f68-9bdf-4ae7-80ac-d3e92d38a700" />

Finally, Set `Mask` to 1 and you may add a price or set `Gender` condition if desired.

Be sure to save your project.

#### Creating the Accessory: Shop
Next, we will add our accessory to the Accessory Shop. Under  the `Shop` tab, there should be another tab label `Accessory`. Click it and there will be various chapter conditions. Open the `M005` condition.

Click the `...` menu of "Training Wear" and select `Insert Below`. This will add a new blank entry below Training Wear.

<img width="845" height="459" alt="Screenshot 2026-08-02 171749" src="https://github.com/user-attachments/assets/40154a54-173a-4abe-842f-88cb954c5bf0" />

Open the new entry labeled "{unknown accessory}" and set the `Item` field to `AID_UnityChanSunnySideUp`. Leave `Condition` blank.

<img width="845" height="459" alt="Screenshot 2026-08-02 171943" src="https://github.com/user-attachments/assets/aa03373b-3b23-4235-9e87-133cfb9cd5d0" />

Be sure to save your project.

#### Creating the Accessory: AssetTable
Next, we will add our AID to the AssetTable. Open the `Asset Table` tab and search for "PID_ウマ". Click the entry then open the `...` menu left of the search bar and select `Insert Below`.

<img width="845" height="459" alt="Screenshot 2026-08-02 172256" src="https://github.com/user-attachments/assets/1b361541-ec20-4a4c-be25-6ac46c78b422" />

Now search for "{unnamed}" to find the blank entry. Under 'Condition" select the + button and set the condition to be `AID_UnityChanSunnySideUp`. Add two more conditions for `!チキ` and `!竜化`, then set `Mode` to be 2.

<img width="845" height="459" alt="Screenshot 2026-08-02 172603" src="https://github.com/user-attachments/assets/8b3bb81b-6ec1-4f5a-8fad-f946454952da" />

Finally, set the `DressModel` to be `uBody_Unity0AF_c000`.

Be sure to save your project.

#### Expected mod file layout

After building your mod and setting up the MSBT and XML files, this is what should be in your mod's folder.

<img width="398" height="441" alt="image" src="https://github.com/user-attachments/assets/4689a2ef-7ad4-4429-8778-f0894245b9d0" />

You may have some extra files in your data folder, such as `catalog.json` and `catalog.meta`. It's safe to delete those.

Now, you can start Engage and go to the costume shop, and equip the costume!

### Testing your model in Engage

<img alt="" src="https://github.com/user-attachments/assets/9b1aa5df-aef9-4906-bf15-0167fa985fda" />

If your costume is missing from the shop, make sure you set up the Item and and Shop XMLs and they are in the right folders.
If equipping the costume gives you a floating character head, make sure your bundle is in the [expected folder](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-Tutorial#expected-mod-file-layout).

This is a good start! 

But the hood part looks weird, especially on characters with long hair like Alear where the hair passes right through.

For this tutorial, we'll delete the hood part of the `Hoodie`.

Quit Engage for now, and let's return to Blender.

### Continued refinement of the model

#### Deleting the `Hoodie`

Back in Blender, select the Hoodie and enter Edit Mode.

<img alt="image" src="https://github.com/user-attachments/assets/c69536d5-1176-4924-8909-b34f1b512f7e" />

Things are a bit cluttered, so let's temporarily hide everything else.

In the menu, choose to View -> Local View -> Toggle Local View.

<img alt="image" src="https://github.com/user-attachments/assets/4e5f13c7-e041-4ff6-99e5-110921e76519" />

Your viewport should look something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/1e32d56a-ff55-41c8-8be1-cf42c0f82374" />

Now, alt-click on one of the edges in this ring around the neck part of the Hoodie.

<img alt="image" src="https://github.com/user-attachments/assets/43342f1d-0716-4483-b210-d64a1766438e" />

Choose `Vertex -> Rip Vertice`s, then Enter twice.

<img alt="image" src="https://github.com/user-attachments/assets/1326d3ae-59d6-4e8c-abbe-4afde1c86c93" />

Now, select any vertex in the hood, and choose `Select -> Select Linked -> Linked`

<img alt="image" src="https://github.com/user-attachments/assets/29915a4c-70d0-4fdb-a00c-099b4498c992" />

Your selection should look like this:

<img alt="image" src="https://github.com/user-attachments/assets/98f2ceb2-d99a-472f-839a-19bfa9caa481" />

Press the `X` key, and choose `Vertices` to delete these vertices.

<img alt="image" src="https://github.com/user-attachments/assets/f25bc5a8-37b6-4e3a-acfd-eaf09d6a5e67" />

<img alt="image" src="https://github.com/user-attachments/assets/ee8c142d-c34f-44ae-ba0f-27e376f43736" />

Use `View -> Local View -> Toggle Local View` and show everything again.

<img alt="image" src="https://github.com/user-attachments/assets/afd7c23b-d896-4bd2-85b4-63da19fe27ef" />

### Exporting into the Unity project directly

If we export the FBX file directly onto the copy that Unity has in the Asset folder for the project, the Prefab will be automatically updated.

Back in Unity, locate your Unity chan FBX file in the Project view. It should be in the Assets folder where we first put it. Make sure you aren't looking at the prefab.

Right-click on it, and choose `Show in Explorer` for Windows, or `Reveal in Finder` for Mac. This will show where Unity's copy of this FBX is.

### Exporting in Blender

Back in Blender, export your FBX and overwrite the on in the Unity project's Asset folder.

When you open Unity, the model should be updated automatically like so:

<img alt="image" src="https://github.com/user-attachments/assets/f528adff-8751-4157-bbc9-69527680c182" />

You can now build the project again from the `Divine Dragon -> Divine Dragon Window -> Build`

Now, we can check the costume again in Engage.

#### Checking the costume
The costume looks better now!

<img alt="" src="https://github.com/user-attachments/assets/d6df5702-6105-4d2b-9f76-42cc9c002666" />

<img alt="" src="https://github.com/user-attachments/assets/4ed43b79-57cf-4e47-8ad5-703705040607" />

Next, we'll bring in the `stocking` and `boots`.

### Preparing the stockings and boots.

While we'll be using similar techniques to what we saw above, we will now introduce more keyboard shortcuts to work more efficiently.

Back in Blender, make sure you're in `Object Mode`, and select the boots (named `Bootes` in the model).

Then use `View -> Local View -> Toggle Local View` to show just the boots. You can also use the `/` key as a hotkey for this.

<img alt="image" src="https://github.com/user-attachments/assets/90f5389e-39bb-4ec6-a563-8862820a467a" />

For some reason, this model included the `Hoodie` horns as part of the boots object. Let's delete them.

#### Selection method: Select Linked with `L` key

We've used `Select -> Select Linked -> Linked` a few times, but there's actually a keyboard shortcut for this.

Enter edit mode, and hover your mouse over one of the horns.

<img alt="image" src="https://github.com/user-attachments/assets/80ad0ce8-c39c-44fb-893f-1d727020adae" />

Then press the `L` key to Select Linked.

<img alt="image" src="https://github.com/user-attachments/assets/b4215b9d-652b-4c80-91db-4ba78720857b" />

Note that in the lower left corner, a set of options appears for selection. We can use the Delimit: Normal option, which should be selected by default. 

Now, with the one horn still selected, mouse over the other horn and press `L`.

Both should be selected now.

<img width="367" height="204" alt="image" src="https://github.com/user-attachments/assets/dd32cb37-c896-48f0-8b76-6541e1911f0b" />

You can use the `X` to delete their vertices now.

We will be left with just the boots. 

<img alt="image" src="https://github.com/user-attachments/assets/b9ebf8d6-6ee3-4f06-9ae7-05534832a46f" />

#### Selection method: Select Box with X-Ray

Let's try to select the leg brace to separate it from the `Bootes` object.

Hover over it, and use the `L` key to select linked.

<img width="564" height="621" alt="image" src="https://github.com/user-attachments/assets/64ca40b0-4787-4a33-b9f0-bb7432f031af" />

Notice that this only selected part of the brace. While we could use hovering and `L` to select the rest of the pieces, in this case, it will be faster to use the Select Box.

We can use the Shift-Space combo to bring up some quick options, including choosing the selection mode.

<img alt="image" src="https://github.com/user-attachments/assets/c0bed31d-e6aa-4ec9-8a64-0d57021b2dde" />

Then, click and hold the first option to see your choices.

<img alt="image" src="https://github.com/user-attachments/assets/404249ae-f47a-48d7-bd6e-2021c29b9d86" />

If you aren't already using Select Box, choose it now.

Now, check if you are in X-Ray mode. If you aren't, use Alt-Z to toggle it on.

Then, draw a box around the leg brace.

<img alt="image" src="https://github.com/user-attachments/assets/850f64fd-e3fb-4a4f-aa1a-b1952d64cac7" />

You can orbit around the model to make sure you selected all the vertices.

<img width="535" height="737" alt="image" src="https://github.com/user-attachments/assets/64007b11-eb13-47f1-95f0-673c35ebef53" />

If you didn't turn on X-Ray mode, you might see something like this where only the vertices that were visible from your selection angle, are actually selected. If this happened to you, make sure X-Ray is turned on with Alt-Z and select it again.

<img width="534" height="659" alt="image" src="https://github.com/user-attachments/assets/c2c9b59c-3dcf-460b-a08c-5e018aab6932" />

#### Shorcuts for separating and parenting

To separate out this object, you can use the `P` key. You can remember this as `P` for seParate.

<img width="716" height="167" alt="image" src="https://github.com/user-attachments/assets/3a523200-afcd-40fe-8eeb-acc269c7d7ae" />

Choose `Selection`, and you should see something like this.

<img alt="image" src="https://github.com/user-attachments/assets/4d2f7cb1-9e89-426e-a455-e965540ed571" />

Rename the `Bootes.001` object to be `Leg Brace`, and move it under the `meshGP` object.

Last time, we used `Object -> Parent -> Object` to parent objects, but we can also drag-and-drop in the side panel.

Click on `Leg Brace`, then start holding the Shift key. Drag it on top of the meshGP object, and then let go of the mouse click.

<img alt="image" src="https://github.com/user-attachments/assets/45c84488-1c72-45d8-8914-29c09a9f0247" />

<img alt="image" src="https://github.com/user-attachments/assets/3a226002-fffd-41ed-b8e0-32f58979cdeb" />

You should end up with something like this. Note that you are able to do this in both Object and Edit mode.

#### Analyzing symmetry in UV Maps

We will be using the UV map to help us prove that the boots are symmetrical. You can skip ahead to the next section if you aren't interested in this section.

In the top bar, find the label `UV Editing`.
<img width="498" height="56" alt="image" src="https://github.com/user-attachments/assets/0166770c-3b1c-4e0c-94d9-8a48bfe8eb16" />

Click on it.

You should see something like this. If not, select the `Bootes` object, and enter edit mode.

<img alt="image" src="https://github.com/user-attachments/assets/706dccb7-06d5-4faa-b04d-1dcd0bf11227" />

Press and hold the Z key, and drag your mouse down in the direction of Material Preview, then release the mouse.

<img alt="image" src="https://github.com/user-attachments/assets/b599f1f9-8911-4f7a-9a33-f621958a5993" />

The left side is a view of the UV Map and the texture that is being applied. 

On the right side in the viewport, hover over the tip of one of the shoes, and use the `L` key to select.

<img alt="image" src="https://github.com/user-attachments/assets/75ee19c2-de55-4a75-a9a2-b8499ce5f13c" />

Notice how the corresponding parts of the UV Map light up along with the vertices you selected. The UV Map defines what part of the texture should be drawn onto what parts of the mesh.

Now, deselect the vertices by clicking off of the shoe. Then, on the other shoe, do the same L selection.

<img alt="image" src="https://github.com/user-attachments/assets/50ff9532-fbeb-4902-a4f2-a14d9465fb8c" />

Notice that the same areas became highlighted in the UV Map. 

This is because the UV Maps are right on top of each other, and mirrored.

To see this clearly, make sure you have X-Ray mode on, and select this part of the shoe with Select Box, and then the other side.

<img alt="image" src="https://github.com/user-attachments/assets/34556ca1-dff1-4130-870e-d04bff1dde70" />

<img alt="image" src="https://github.com/user-attachments/assets/d85ecf03-28c3-4fb6-a728-b4c4d6d04d41" />

Finally, with Mirror Mesh editing on, try dragging on side of the boots a bit.

<img alt="image" src="https://github.com/user-attachments/assets/58419798-a422-4a91-b46b-9521307e20e1" />

This shows that the vertices and the textures are mirrors of each other.

#### Mirror Modifier

Since the shoes are mirror images of each other, this actually lets us take a shortcut when fitting the shoes. 

We will keep just one shoe, fit that, and then mirror it afterwards. 

One shoe will be easier to edit as we rotate around different angles.

Return to Layout mode in the top bar, enter edit mode, and Select Box one of the shoes.
<img width="482" height="479" alt="image" src="https://github.com/user-attachments/assets/5682422a-00b2-4aa3-bf89-abf1e0b98517" />

Then, delete it.

<img width="485" height="445" alt="image" src="https://github.com/user-attachments/assets/3ea8369e-e2b2-4398-b865-4153de42fea2" />

Now, go to the Modifiers tab, and click `Add Modifier`

<img width="806" height="460" alt="image" src="https://github.com/user-attachments/assets/c4b486e9-f66d-4ea6-add9-4a48fe5d0b9d" />

Type in `mirror` and choose it

<img width="499" height="258" alt="image" src="https://github.com/user-attachments/assets/56745913-ccdb-43e0-91bb-c23cc2eb2164" />

You should see something like this now. Notice how although one side has vertices, the other side does not.

<img alt="image" src="https://github.com/user-attachments/assets/d8fe0e49-d196-4124-9c28-5cb783d4786c" />

Exit `Local View` with the `/` key if you haven't already. 

The move the boots under meshGP.

<img alt="image" src="https://github.com/user-attachments/assets/af44255a-ce8f-4eb1-8a7f-024f4d3a8eb7" />

Before fitting the shoes, let's also bring in the `LowerBody` parts.

#### Rest of the pieces of `LowerBody`

Unhide the `LowerBody` object, and then enter `Local View` (`/`).

<img alt="image" src="https://github.com/user-attachments/assets/d670f37c-2d2e-4e34-a9b8-f826678e812c" />

Enter Edit Mode, and use the `L` key to select these parts.

<img alt="image" src="https://github.com/user-attachments/assets/05b20199-1f0a-4bb6-960a-bd321c22c632" />

Use `P` to seParate them out.

<img alt="image" src="https://github.com/user-attachments/assets/de849a28-5c84-4ff9-bacf-8dabd00609b0" />

Return to Object Mode (you can switch back with the `Tab` key) and hide `LowerBody`, leaving only the legs and the `Stockings`.

<img alt="image" src="https://github.com/user-attachments/assets/51db8f5f-03be-426f-8bfa-6e1664598859" />

Select ``LowerBody`.001`, and use `Tab` to enter `Edit Mode`.

Find the ring separating the `Stockings` from the legs, and Alt-click on one of the edges.

<img alt="image" src="https://github.com/user-attachments/assets/0a67f4be-ad77-4641-a422-f37ea95d46bc" />

Last time we used `Vertex -> Rip Vertices` to separate the vertices, but we can also use the `V` key. To remember this, visualize the V as two lines separating and being ripped apart.

With the ring selected, press `V` and then `Enter` to confirm.

Then, use the `L` key and select the legs skins. Delete them with `X`.

<img alt="image" src="https://github.com/user-attachments/assets/a85f83d5-f88c-4a2b-893c-d50194b2f56e" />

You should be left with this.

<img alt="image" src="https://github.com/user-attachments/assets/4c051460-2e38-4e46-a8fb-71daa6f3f176" />

Exit `Local View` (`\`) and return to Object Mode. Rename these objects to `Stocking` and `Straps` for now, and put them under `meshGP`.

<img alt="image" src="https://github.com/user-attachments/assets/3da52984-6b64-48a3-8bbb-358842ce1de4" />

#### Fitting the stocking

In Object Mode, select the Straps, Leg Brace, and Bootes one at a time, and use the `H` key to hide each of them them. (You can remember this with `H` as Hide 😊).

You should be left with just the Stocking.
<img alt="image" src="https://github.com/user-attachments/assets/6343dda8-ce41-4795-b6a2-0c56bc31f8b0" />

#### Shrinkwrap Modifier

The Shrinkwrap modifier makes it so that a mesh will try to wrap around another mesh. We will use the Shrinkwrap modifier to help us wrap the stocking around the leg.

Select the stocking and enter Edit Mode.

Go to the Modifier tab, and add the Deform -> Shrinkwrap modifier. 

<img width="808" height="358" alt="image" src="https://github.com/user-attachments/assets/7ff32d28-cfba-4522-9070-1179d08b25c7" />

Nothing will change in the viewport yet.

For `Wrap Method`, choose `Target Normal Project`.
For `Snap Mode`, choose `Outside Surface`.
For `Target`, search for `uBody` and the choose `uBody_Base0AF_c000_Skin`. At this point, you will notice something changing in the viewpoint.
For `Offset`, type in `0.005`.

You should see something like this now:

<img alt="image" src="https://github.com/user-attachments/assets/a457e90a-0122-44cb-87e6-2cf9605f16e8" />

Notice how the vertices are not matching where the stocking visually is now. 

The Shrinkwrap modifier will try its best to wrap the stocking over the surface of the base body, without modifying the underlying vertices until the modifier is applied, which we will see later.. 

Now, we can edit the mesh with our usual tools to better position the mesh over the base body.

The stocking is a bit rotated compared to the Engage leg. 

Make sure that the camera is facing straight on at the body by using the [Navigation Gizmo](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/introduction.html#navigation-gizmo)

Use the A key to select all the vertices, then the `R` key to Rotate vertices to better match the leg angle. Click to confirm.
Don't worry if this messes up the shrinkwrap temporarily.

<img alt="image" src="https://github.com/user-attachments/assets/1eb698c6-1340-413c-8708-4905b1a022f4" />

<img alt="image" src="https://github.com/user-attachments/assets/7f5b7e46-6299-44dd-a225-e9f3d5a12cf8" />

Then, use the `G` key to move it back to a better position.

<img alt="image" src="https://github.com/user-attachments/assets/978e6f8e-e04f-4b07-b1b3-bd3be3542826" />

There's still some parts of the shin showing. Use the Navigation Gizmo to switch to the side view.

<img alt="image" src="https://github.com/user-attachments/assets/f8c8c5e1-a875-4849-9341-11ede34db891" />

Using the `A` key again to select everything, use `R` to rotate the leg to be more aligned, and then use `G` to move it back in place.

<img alt="image" src="https://github.com/user-attachments/assets/ec158e77-fa0f-490b-aa49-a927f59656d9" />

<img alt="image" src="https://github.com/user-attachments/assets/19d64f92-394d-449c-817b-38466e7e2e35" />

Go into `Object Mode` again and move the camera around a bit to inspect your work. If you wish, you can lower the offset below `0.005` for a tighter fit with the leg, though too close and the leg may start clipping through and you'll have to make more adjustments.

<img alt="image" src="https://github.com/user-attachments/assets/c82e4bfd-c4e8-45b6-b73d-582bef08d64f" />

If there are any parts of the base skin poking out, you can return to Edit Mode and move some vertices so that it'll fit better.

Don't worry if this part of the stocking stripes looks a little warped - one of the Straps pieces will cover it later.

<img width="283" height="400" alt="image" src="https://github.com/user-attachments/assets/5408a491-d5f9-4170-92ca-2dece727ad18" />

When you're happy with the results, make sure you're in `Object Mode`, and go to the Modifier tab and for Shrinkwrap, click the down arrow that is next to the little camera icon. Then click Apply. If Apply is greyed out for you, make sure you're actually in `Object Mode`.

<img width="794" height="455" alt="image" src="https://github.com/user-attachments/assets/8f6357c2-7b9f-49f9-8470-4406bd6f1190" />

Now, return to Edit Mode for the `Stockings`, and notice that the vertices have actually moved to be in line with where the stocking is visually.

#### Testing the stocking

For the `Character1_Reference` Armature on the Stocking, change it to be `uBody_Base0AF_c000`, go to the Vertex Groups tab and delete the existing groups.

<img width="764" height="188" alt="image" src="https://github.com/user-attachments/assets/176c6f43-319a-4e7a-8529-a4bdca832a47" />

<img width="794" height="534" alt="image" src="https://github.com/user-attachments/assets/e07b40aa-c51e-401d-9be0-7419090bff9e" />

Then, making sure you have the Stocking selected, use Robust Weight Transfer and Transfer Weights.

Select the Engage bones, and turn on Pose Position.

<img src="https://github.com/user-attachments/assets/7b38a698-390c-4155-afdc-44c99bb66015" />

You should see something like this now.

<img alt="image" src="https://github.com/user-attachments/assets/fc02463a-fe1a-43b5-b58a-e85793d1822a" />

If you aren't happy with the results, you can go back and adjust the fit of the stocking to your liking, but if you do, you must to retransfer the weights again.

#### Fitting the Straps pieces

Put the bones back into Rest position, and show the straps now by clicking its eye in the side panel.

<img  alt="image" src="https://github.com/user-attachments/assets/b61dd1e2-539e-45b8-9380-06793bf4d8d2" />

In case you don't remember where the straps are supposed to go, here's a screenshot of the costume.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/36a0234a-c17b-44e7-adce-21dcd8e4dcb9" />

Jumping into UV mode for a bit and testing with the Mirror edit mode, we can actually see that the two larger leg straps are mirror images.

<img width="400" height="430" alt="image" src="https://github.com/user-attachments/assets/310fe857-d3f2-4698-b825-0046ec02e64f" />

<img width="400" height="443" alt="image" src="https://github.com/user-attachments/assets/929896ca-6368-4f52-873e-6acadd7b709c" />

Back in Layout mode, use Select Box and grab this leg strap. Make sure Mirror editing is on for the X axis

<img width="579" height="288" alt="image" src="https://github.com/user-attachments/assets/0c76a3e5-5730-4d82-a0c1-946014a94a74" />

Checking for the side view, we can see it isn't quite aligned with the leg.

<img alt="image" src="https://github.com/user-attachments/assets/32ab0e7d-8fd0-4f82-a0c5-52ba533d544d" />

Use `G` to move it a bit,

<img width="386" height="357" alt="image" src="https://github.com/user-attachments/assets/59dd23c8-eb54-43d6-8564-1b165cfd30ff" />

Then R to rotate it.

In my case, even after my adjustments, orbing the camera around to the back shows some clipping into the leg here.

<img width="739" height="524" alt="image" src="https://github.com/user-attachments/assets/aed2f43e-bb6a-4a1e-8869-70b3e39c5634" />

Using the Navigation Gizmo, set a view that's straight on the back, and use the S key to scale the strap up a bit.

<img alt="image" src="https://github.com/user-attachments/assets/180bf145-5b40-4416-b57e-cbb1b740bbe3" />

Then use `G` again to move it back in place.

Here it seems like the strap is a bit loose in the back.

Using alt-click, select the loop here. 

<img width="608" height="482" alt="image" src="https://github.com/user-attachments/assets/d75f0576-79cf-4908-ba88-da2b35436df5" />

Then with propotional editing turned on (`O` key is the shortcut), try moving it closer to the leg while constraining on the Y axis with the Y key.

Depending on the size of your sphere of influence, you may find that the smaller bottom strap we aren't intentionally editing is also affected. To mitigate this, you can turn on the "Connected Only" feature for proportional editing.

<img width="207" height="298" alt="image" src="https://github.com/user-attachments/assets/d83802d5-66c3-428e-81a6-3855c36bc117" />

Repeat this fitting on the front side of the strap as well.

<img width="604" height="417" alt="image" src="https://github.com/user-attachments/assets/05c4c5fb-6a23-48d7-9a59-53b76d132228" />

And for the sides, you can use the Select Box and a move.

<img width="874" height="355" alt="image" src="https://github.com/user-attachments/assets/b0c72077-ed87-4584-95c4-e24fd7cb2441" />

Repeat what we did above for the smaller leg strap.

Here is my before and after:

Front
<img width="326" height="146" alt="image" src="https://github.com/user-attachments/assets/c92d829c-bbfb-4fc1-a2fd-a922ca579296" />
<img width="329" height="176" alt="image" src="https://github.com/user-attachments/assets/8a26c740-6242-4172-b169-b3c56e9b91f0" />

Side
<img width="326" height="158" alt="image" src="https://github.com/user-attachments/assets/7f69cebe-7ab3-4d3d-af4e-6068a04aae0a" />
<img width="389" height="157" alt="image" src="https://github.com/user-attachments/assets/e0e973dd-fddb-4879-bc0b-a5d238419934" />

Back
<img width="342" height="115" alt="image" src="https://github.com/user-attachments/assets/c8cbe1f3-4cab-4f07-9a66-cda2123c932c" />
<img width="377" height="131" alt="image" src="https://github.com/user-attachments/assets/64ee204d-cb7d-4953-8272-391b190d2513" />

#### Leg warmer

We can place this into a better position by selecting its vertices and using G to move them in place.
Don't worry about it being perfect for now, as we'll be adjusting its position later after fitting the boots.

Before:
<img width="511" height="391" alt="image" src="https://github.com/user-attachments/assets/0707dcf3-b5b4-44d6-a7b8-44b42d63d602" />
<img width="451" height="317" alt="image" src="https://github.com/user-attachments/assets/9a2c3bdf-4ecc-4816-b953-dbfa5cf92291" />

After:
<img width="539" height="323" alt="image" src="https://github.com/user-attachments/assets/613eee0e-db1a-40dc-bb44-97c423d11b2c" />
<img width="444" height="283" alt="image" src="https://github.com/user-attachments/assets/6e016b14-8d9e-41c4-9486-15b80ade8a4c" />

#### Weight transfer and test

Do the usual steps for weight transferring, and then test out the fit with an animation.

<img alt="image" src="https://github.com/user-attachments/assets/78b8cc8e-5e8d-4a81-ac66-1f4fb89d28da" />

If you see any spots peeking out that you don't like, you can adjust the mesh in Edit Mode, retransfer weights, and preview again.

#### Leg Brace

Show the leg brace again, and enter Edit Mode.
<img width="434" height="332" alt="image" src="https://github.com/user-attachments/assets/62a189a7-d96b-40b4-834e-c91fd92d4a87" />

Using the techniques we've covered, position, scale, and rotate the leg brace to your liking. Remember to use Y, X, and Z to constrain your edits as needed.

I ended up with something like this: 

<img width="488" height="320" alt="image" src="https://github.com/user-attachments/assets/a9264bbe-b336-42c4-9675-feeaa7f39819" />

Do a weight transfer and check how it looks.

#### Fitting the "bootes"

Unhide the boots, and go to the front view.

<img alt="image" src="https://github.com/user-attachments/assets/df0949bb-e073-46d4-a81a-ae38aadb84f2" />

We can see that the bootes aren't quite aligned with her feet. We can quickly fix this in Object Mode, so let's try moving the shoe over the foot with G.

But something is wrong! Both boots moved together and now the other shoe is very off.

<img width="370" height="275" alt="image" src="https://github.com/user-attachments/assets/4300c7ff-9082-4edf-b0df-7d764d15355f" />

This is because by moving in Object mode, we moved the entire object, origin point and all. 

Going back to the Modifier tab and to our Mirror modifier, for `Mirror Object`, choose our uBody.

<img width="753" height="230" alt="image" src="https://github.com/user-attachments/assets/07ad22ea-2edf-43a9-9fc2-2a70d19e8464" />

Now the mirror will be what we expect no matter where the bootes' own origin is.

<img width="544" height="377" alt="image" src="https://github.com/user-attachments/assets/00b50936-a246-4f34-b0f2-17ad3fca5e43" />

Checking in the side view, we can see the shoes are a bit too far back.

<img width="573" height="352" alt="image" src="https://github.com/user-attachments/assets/64047318-8c17-4324-834e-2e0c31b8a961" />

This can also be rectified with a move.

<img width="504" height="302" alt="image" src="https://github.com/user-attachments/assets/518b4710-6cee-4734-86ae-4907fbc633c3" />

Looking at the front, the toes are sticking out a bit.

<img width="555" height="407" alt="image" src="https://github.com/user-attachments/assets/edb3a18d-43b0-4fa8-8733-92d3eb9fa83b" />

We can enter mesh mode, and switch to top view. Using Select Box, and making sure you have X-Ray mode turned on (with Alt-Z), select the toe tips.

<img width="929" height="514" alt="image" src="https://github.com/user-attachments/assets/77ade9fc-6dc6-4307-9c31-5748227985b3" />

With Proportional Editing on, lengthen the shoes a bit, using Y to constrain the move.

<img alt="image" src="https://github.com/user-attachments/assets/deaf9100-b78a-4a0d-adc7-44906309f883" />

If the side of the foot is sticking out a bit, you can select a vertex and pull it out out a bit with constrained move.

<img width="735" height="602" alt="image" src="https://github.com/user-attachments/assets/2cbef539-1b06-470c-a00f-27a8ee2101f9" />

Like so.

<img alt="image" src="https://github.com/user-attachments/assets/ed7deabe-e799-4919-9420-fa7176bdb75b" />

In my case, the bottom of the foot was also sticking out a bit, so I just moved the shoe down, using `G` and `Z` to constrain.

<img width="798" height="686" alt="image" src="https://github.com/user-attachments/assets/6b4ad538-3e4d-4f14-922d-37b2cf7eee14" />

When you're happy with where the boots are apply the Mirror modifier, which will make the mirrored boot real geometry again.

<img width="761" height="232" alt="image" src="https://github.com/user-attachments/assets/7a35a095-c9fa-447b-9e15-4b0692449343" />

Afterwards, delete the existing vertex groups and do the weight transfer steps.

If part of your stocking is sticking out of the boot, you can go to edit mode for the stocking, select the vertices that should be covered by the boot, and delete them.

For me, this black spot on the shot was the `Stockings` sticking out.
<img width="292" height="312" alt="image" src="https://github.com/user-attachments/assets/aa13483d-11df-4738-befe-05d416936b01" />

<img width="461" height="418" alt="image" src="https://github.com/user-attachments/assets/cec72aa0-8dd4-424b-b813-8f96838a4f85" />

<img width="250" height="249" alt="image" src="https://github.com/user-attachments/assets/a16c3547-c039-4587-8bbf-12b40b3140a8" />

Now, adjust the leg warmers if you need to. If you wish, you can separate it our with `P` for easier manipulation without messing up the other leg strap pieces. Remember to transfer weights again as needed if you make adjustments.

<img width="613" height="534" alt="image" src="https://github.com/user-attachments/assets/65101e35-22e8-4866-933c-44697eb85726" />

<img width="442" height="489" alt="image" src="https://github.com/user-attachments/assets/a53a37a2-1540-4fb2-a88f-ce72c0e16594" />

Here's how things look for our model now:

<img alt="image" src="https://github.com/user-attachments/assets/a5fcfbfe-91d5-4f7f-8b42-42f0ade5d868" />

While we still have some pieces left, for now, we will move on to bringing this into Unity for a test build.

Apply the scaling for our new pieces.

Remember to export in Rest mode, with the right settings as described previously. If you have quit Blender since your last export, your settings will be reset.

Export over your FBX that's in the Unity project.

#### Prefabs and dealing with new mesh pieces

Going back to Unity, open your SampleScene if it isn't currently open. 

Notice that unlike last time where the deleted `Hoodie` was immediately reflected in our model in the scene, this Unity-chan costume does not have our new parts. 

<img alt="image" src="https://github.com/user-attachments/assets/ff5bce88-9ff9-4bb5-89bd-a2c069d476d3" />

However, if we click on the FBX file, the preview shows that indeed the new pieces are present.

<img alt="image" src="https://github.com/user-attachments/assets/fd7d3f8c-f486-4f19-9a3c-2cfd3a3494c5" />

Try dragging that FBX into the scene view.

<img alt="image" src="https://github.com/user-attachments/assets/0f89ec62-2db7-4cf6-85d2-641d983d8959" />

Then click on the red arrow and put it next to your existing Unity-chan costume.

<img alt="image" src="https://github.com/user-attachments/assets/b3ff721e-bf0c-484d-bc83-a747aa0a78d8" />

What's going on?

Twirl open both Unity-chan object meshGP objects.

<img width="294" height="390" alt="image" src="https://github.com/user-attachments/assets/3613430d-b4cc-42ec-b6af-f0d5a5ae5c31" />

From the hierarchy, we can see that the old prefab indeed doesn't have any of the new pieces. This happens because prefabs does not automatically update to include new pieces. 

While it is possible to edit a prefab manually to add in the new pieces, it's often just quicker to remake the prefab entirely. 

Navigate to `Assets/Share/Addressables/Unit/Model/uBody/Unity0AF/c000/Prefabs/uBody_Unity0AF_c000.prefab` in your Project window, and delete the prefab. If it was present in your Scene, you should also delete it there.

We have a new material to edit here as well, the bootes. Apply the textures the same way we covered before.

Then, repeat the prefab creation steps with the fresh FBX file. 

When you're ready, build the model and load up the game.

Here's what we have now!
<img src="https://github.com/user-attachments/assets/b2c32b89-79f8-479c-a44b-bcf954b800c4" />

Now, let's finish off the rest of the costume back in Blender.

#### Arm wraps

Back in Blender, show the UpperBody object.

<img alt="image" src="https://github.com/user-attachments/assets/ce72d315-c1ac-472a-9f5d-1f61a9fc7850" />

These could be part or a `Shirt` or just arm wraps, but since we already have a Shirt object, we'll refer to them as arm wraps here.

Checking in the UV editing mode, and using L to Select Linked, we can see that the two arms are using the same UVs, just flipped.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/17cf3db6-de38-484e-92b1-b6f04cfb1ad4" />
<img width="200" alt="image" src="https://github.com/user-attachments/assets/76e163eb-cc93-41a0-bcc0-4aa09e8bbf53" />

The wrist ribbon is also its own part selectable with `L`, and is also symmetrical.
<img width="341" height="209" alt="image" src="https://github.com/user-attachments/assets/024a15c5-886e-4467-888d-7e07bc391fc6" />

And finally, confirming with symmetrical editing on and doing a move, we can see the arm pieces are symmetrical. 

<img width="947" height="291" alt="image" src="https://github.com/user-attachments/assets/e86bd0e3-d739-48f6-9a18-cd87023ca2cb" />

We'll delete one side, fit it, and then use the Mirror modifier to bring back the other side.

First, box select one side (make sure X-Ray is on), and separate it with P.

<img width="568" height="250" alt="image" src="https://github.com/user-attachments/assets/d8d63fac-c821-4511-96d2-5779f346574b" />

Select the new object created and hide the old one.

<img alt="image" src="https://github.com/user-attachments/assets/da59e42c-8705-425d-8b65-067837605461" />

Like with the stocking, we don't need any of the skin.

Try using Alt-click on an edge to select the ring that defines the boundary between the hand and the sleeve.

<img width="574" height="427" alt="image" src="https://github.com/user-attachments/assets/a5b54a60-5566-447e-9bc7-5b6999e1146b" />

Unfortunately, because this is not a clean ring, Alt-click will not do a clean selection for us here.

However, we can use the features of Select Linked to help us here.

Hover your mouse over the hand and press `L`.

Everything will be selected, but notice the Select Linked panel in the bottom left.

<img alt="image" src="https://github.com/user-attachments/assets/32a3404b-f584-4a3a-ad38-937c2407d786" />

Press the `UVs` button. Now, only the back of the hand is selected!

<img alt="image" src="https://github.com/user-attachments/assets/ca323e3f-0049-4831-a5bc-9262640257e0" />

Orbit the camera, and `L` above the palm of the hand.

<img alt="image" src="https://github.com/user-attachments/assets/923c4ab6-5352-46b4-a98f-a0d5e08dd3d4" />

But, how did this work? Before deleting the hand, jump back to UV mode for a moment. Let's check what the UV setup looked like for the arm.

Notice how the hand (it looks like a hand shape) is a separate island from the sleeve.

<img alt="image" src="https://github.com/user-attachments/assets/7ca5afc2-64c7-4b5a-bc96-a0db517f6d0f" />

Also note that part of the sleeve is also selected. We need to be careful about how we do this deletion.

Return to `Layout`, and make sure you're in `Edit Mode`.

<img alt="image" src="https://github.com/user-attachments/assets/35681dbc-f057-4050-9114-f668053d1b16" />

With this selected, try pressing X then choose Vertices. Pay attention to the sleeve.

<img alt="image" src="https://github.com/user-attachments/assets/96492aed-3b4a-4987-9ac5-0b4e5af3415f" />

Note how part of the sleeve disappeared!

<img alt="image" src="https://github.com/user-attachments/assets/80ee98f1-c271-4b60-9d61-4ebe06d85535" />

Undo the deletion, and this time use X but choose Faces.

<img alt="image" src="https://github.com/user-attachments/assets/62178da0-d27d-497c-ad34-e0d758946da1" />

The sleeves survived the deletion this time. 

<img alt="image" src="https://github.com/user-attachments/assets/acba3e07-3aa8-4a5b-93dd-5a34d3d7750b" />

There are a few stray pieces of the hand - delete those as well.

<img width="256" height="269" alt="image" src="https://github.com/user-attachments/assets/bf5e4ba8-cc1f-4748-995a-b07c86068609" />

Next, we'll separate the arm wrap part and the hand ribbon. 

We can do this without needing to select anything at all by pressing `P` then choosing `By Loose Parts`.

<img width="608" height="416" alt="image" src="https://github.com/user-attachments/assets/6fcada94-7699-4732-9a5f-0c8c03817672" />

<img alt="image" src="https://github.com/user-attachments/assets/34df8579-0d44-4127-8840-4ea16627eafe" />

Go into Object Mode, and hide the ribbon for now.

<img alt="image" src="https://github.com/user-attachments/assets/075f486c-dbd0-4f08-a8d8-cc6863228875" />

Then, add a Shrinkwrap Modifier to the arm wrap piece.

<img alt="image" src="https://github.com/user-attachments/assets/3e050b77-282a-45df-8742-e58aff6331c2" />

Use these settings:

<img width="756" height="166" alt="image" src="https://github.com/user-attachments/assets/db811137-0bea-4c4d-9109-38a2814dca19" />

Don't be alarmed if the arm wrap looks messed up right now. Once you move the mesh over the body, it will start wrapping around the arm. 

Remember to check different angles!

<img alt="image" src="https://github.com/user-attachments/assets/0c4e015e-2b1e-490f-b722-3725aeb7a345" />

<img alt="image" src="https://github.com/user-attachments/assets/14f7e1fa-720c-49ed-bc0d-4ed7b390746c" />

We can also move the sleeve into further up the arm a bit.

<img alt="image" src="https://github.com/user-attachments/assets/661009eb-98d5-4233-86c9-403a192c588f" />

Checking in X-Ray mode, you can make the fit even better.

<img alt="image" src="https://github.com/user-attachments/assets/10814acf-f2d0-4f6e-9606-19afd3918ffb" />

Feel free to adjust the Shrinkwrap Offset to taste.

Do a check in Object mode, and when you're done adjusting, apply the Shrinkwrap modifier.

<img alt="image" src="https://github.com/user-attachments/assets/90c60ead-38a1-48d9-a052-c8be5f729dca" />

<img width="805" height="451" alt="image" src="https://github.com/user-attachments/assets/f81c4392-4e5f-467e-8f94-b7a1e3dd79e4" />

Now, show the wrist ribbon again.

<img  alt="image" src="https://github.com/user-attachments/assets/888ca261-7ccb-40d4-85c3-a692200273f1" />

And checking from multiple angles, put it around here, and make it fit to your liking.

<img width="555" height="310" alt="image" src="https://github.com/user-attachments/assets/6d39a2b9-6240-46b0-9084-61e42d0d3db9" />

Back in Object mode, select the arm wrap and ribbon, and use Ctrl-J to join them. If Ctrl-J didn't work, make sure your mouse is hovering over the viewport, and not the sidepanel.
<img width="578" height="431" alt="image" src="https://github.com/user-attachments/assets/8db10b18-8960-4836-b7f2-6eaaa9c8601a" />

Rename the resulting object `Arm Wrap`, and Shift-drag it into the meshGP object.

<img alt="image" src="https://github.com/user-attachments/assets/f94cac3a-a458-44e7-b29e-ae2766d4295f" />

Add the Mirror modifier. Double check that the symmetry is what you expect.

<img alt="image" src="https://github.com/user-attachments/assets/f4afb9f3-7950-4755-81bd-c7739263cbda" />

Depending on how you moved and joined your objects, it's possible the origin is not in the center. If you see something like below, you can choose the Mirror Object to be the uBody.

(Unexpected symmetry)
<img alt="image" src="https://github.com/user-attachments/assets/16b28536-aac5-4e87-aa78-70280fad1d38" />

(With the fixed applied)
<img alt="image" src="https://github.com/user-attachments/assets/d61024a4-5256-48ac-a737-f08e43497611" />

Now, apply the Mirror modifier.

<img width="766" height="180" alt="image" src="https://github.com/user-attachments/assets/a46daa73-6b1d-4c96-845f-974ed6195b3c" />

Do the usual of clearing out the unneeded vertex groups, setting the right armature, and doing the weight transfer.

<img alt="image" src="https://github.com/user-attachments/assets/83fba586-9dee-46e4-bc9f-aa8f71a78c8b" />

Your arm wraps should be attached nicely now.

#### Choker

Now for our last clothing piece.

Unhide the UpperBody piece.

<img alt="image" src="https://github.com/user-attachments/assets/e3ba1896-347a-4486-bf70-798da6d606d8" />

In Edit Mode, use L to select the choker piece. Then use P to separate the selection out.

<img width="821" height="330" alt="image" src="https://github.com/user-attachments/assets/e8d2498c-d68b-45f4-837d-b5a995834e8d" />

Hide the UpperBody, and rename the new piece `Choker` and shift-drag into meshGP.

<img alt="image" src="https://github.com/user-attachments/assets/205c851e-f9ac-455a-b031-d40d511be556" />

Enter Edit mode and place it how you like. Remember to use X, Y, Z to constrain while moving and scaling.

We'll end up with something like this:
<img alt="image" src="https://github.com/user-attachments/assets/d647a6d4-e12d-4043-b644-2db5adcbc9e1" />

Do the usual weight transfer steps, and check the results in the animation.

<img  alt="image" src="https://github.com/user-attachments/assets/39451f31-de94-4711-9d4a-82daee0cdc5d" />

#### Outlines
To make sure outlines look proper on the costume, we need to apply their scales and give them a red vertex color.

Here's how your model will look in game depending on the lack or presence of vertex colors.

Left: No vertex colors.  Right: Red vertex colors
<img alt="vertex color compare" src="https://github.com/user-attachments/assets/832f50d3-63bb-436f-9b26-483b1f3bea29" />

Notice how much stronger the outlines are on left side versus the right.

First, check that all the pieces for the costume have their scales applied. 

For example, here we have these Straps objects the scale is still 0.010.

<img alt="image" src="https://github.com/user-attachments/assets/1d79ddc0-1fc2-485c-b737-cf99032e8537" />

We can apply the scale with Ctrl-A, and choosing All Transforms.

<img alt="image" src="https://github.com/user-attachments/assets/80b43208-25c3-434b-a512-d7fbdb2b1bf6" />

First, let's check out some vertex colors.

Select the skin, and go to Vertex Paint mode.

<img width="382" height="174" alt="image" src="https://github.com/user-attachments/assets/e98fddc3-1446-4e4d-a411-543f3014fa55" />

Then, press and hold Z, and choose Solid mode by moving your mouse to that option and letting go of Z.

<img alt="image" src="https://github.com/user-attachments/assets/34d08393-5cfa-4ced-abb1-73548e532b53" />

Vertex colors are a color value assigned to vertices. It is separate from textures.

If you go to the Data panel and scroll down, you can see the Color Attributes section. 
<img width="806" height="512" alt="image" src="https://github.com/user-attachments/assets/bf28be45-04dc-4ed0-9c05-0421974272f2" />

Try deleting the Col item.

<img width="766" height="138" alt="image" src="https://github.com/user-attachments/assets/d608e0a1-a492-4387-81be-cb783996d70b" />

And you will see the colors have disappeared. Undo it. This is where the color information lives.
<img  alt="image" src="https://github.com/user-attachments/assets/0a023e40-8afe-4660-acfd-7e8921435408" />

To add your own color attribute, to an object's Color Attribute section, and click the + Button, and use these settings

<img width="316" height="181" alt="image" src="https://github.com/user-attachments/assets/1cfe5a91-7857-4f36-bd49-d355c5e23e18" />

The color I chose is hex value `#862222`.

<img width="316" height="409" alt="image" src="https://github.com/user-attachments/assets/3587a739-4637-4f81-88f2-9e5d729508b5" />

After that, your objects will have vertex color. 
<img alt="image" src="https://github.com/user-attachments/assets/40f6ba86-747d-486a-a472-5c5bbfba5dee" />

Some Unity-chan mesh pieces will already have an attribute there. 

<img width="761" height="124" alt="image" src="https://github.com/user-attachments/assets/9526010d-d6be-4036-98be-64855e08ee1f" />

You can safely delete them and continue. Do a rebuild and check in Engage how it looks.

### Final Result

Congratulations on fitting the costume! Make sure to share your screenshots in the Discord.

<img alt="Fire Emblem Engage_026-07-16_00-16-09" src="https://github.com/user-attachments/assets/5e019e95-e80e-47a9-a6ba-3f8d9822ff6e" />

### Next: Texturing Tutorial

We have a tutorial [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Textures-Tutorial) on how to create textures for use in Engage.

### Next: Spring bones tutorial

We have a tutorial [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Spring-Bones-Tutorial) on how to add physics to costumes in Engage.

#### On merging objects
We've kept the different pieces of our costume separate objects for now, for easier adjusting and editing. However, if you inspect the Alear sample model in Unity, you'll see that there aren't that many mesh pieces.

<img width="684" height="388" alt="image" src="https://github.com/user-attachments/assets/bfcb6d2f-a279-467a-ae88-01d6b3c21973" />

When you're ready to make a final build, you can join all the pieces together for the Unity-chan costume. This will help with performance and is how most game costumes are structured. Since this will be a change in the meshes, you will need to remake the prefab.

#### Where to go from here

Try using the costume on other characters and in battle! If you notice anything off, you can always come back and adjust.

If you move parts of the costume to fit better, you should re-run the Weight Transfer so that clothes will move as expected.

The Textures folder also includes the textures for Unity-chan's headphones, if you want to add that finishing touch.

If you find the outline effect to be too strong on certain parts of the costume, you can try adjusting the outline scale for that material - but beware the objects sharing the material will all be affected. You can also try different shades of red for the vertex color!

# Special thanks

Thanks to Redundo being the first to follow this guide and uncover quite a few bugs! Also thanks to Bad for authoring the Astra portion of this tutorial and for additional testing.

# A note to any editors
This is a [Diátaxis](https://diataxis.fr/tutorials/) style tutorial. Please read through the page before making any edits.

### TODOs and future guides!

#### oBody Creation.
How to create models for use in the overhead battle map.

#### Spring bones section
Costume parts that move like hair.

Copy the spring bones from Merrin's tail.

#### Multi creation
How to create a multi texture for a model.
