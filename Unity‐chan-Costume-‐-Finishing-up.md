By the end of this section, we will have the Arm Wraps and Choker added to the costume.
<img alt="image" src="https://github.com/user-attachments/assets/c1747c7b-1101-4a5f-ac4e-1dd8f3ef5c8b" />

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

### Next step: Texturing Tutorial

We have a tutorial [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Textures-Tutorial) on how to create textures for use in Engage.

<img alt="image" src="https://github.com/user-attachments/assets/387071be-9827-4777-be59-6c412f9ed9af" />

### Next step: Spring bones tutorial

If you want to add Unity-chan's tail to this costume, we have a tutorial [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Spring-Bones-Tutorial) on how to add physics to costumes in Engage.

https://github.com/user-attachments/assets/b1b4dbc5-0154-4dcd-b4a4-a2390ab069fb

### Next step: Map model (oBody) tutorial

This tutorial covers how to make a map model for the costume. Click [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90Chan-Map-Model-(oBody)-Tutorial) to check it out.

<img src="https://github.com/user-attachments/assets/ead99102-0182-4423-80d6-5e921a718246" />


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