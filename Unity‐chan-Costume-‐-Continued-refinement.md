By the end of this section, we'll have more parts of the costume fitted, like so:

<img src="https://github.com/user-attachments/assets/b2c32b89-79f8-479c-a44b-bcf954b800c4" />

### Preparing the stockings and boots.

While we'll be using similar techniques to what we saw before, we will now introduce more keyboard shortcuts to work more efficiently.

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

Now, let's finish off the rest of the costume back in Blender. Click [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-%E2%80%90-Finishing-up) to continue.