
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

Here's some explanation about how animations work. If you just want to get things working, you can skip ahead to the next section.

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

We will be preparing our costume to try in the game in the next step. Save your project, and continue onto the [next section](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90Chan-Costume-%E2%80%90-Preparing-for-Export).