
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