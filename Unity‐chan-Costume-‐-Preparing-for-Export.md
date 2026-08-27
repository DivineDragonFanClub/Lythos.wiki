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

Next, we'll be setting up the Unity project needed to build the model to test in Engage.

Click [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Unity%E2%80%90chan-Costume-%E2%80%90-Building-the-costume-in-Unity) to continue to the next section.