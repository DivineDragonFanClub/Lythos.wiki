This guide covers how to make edits to uHeads in Blender to later be imported into Unity, then Fire Emblem Engage. In this example, I will be editing Citrinne's head (uHead_c252) to use Corrin's ears (uHead_c585). The following guide was done in Blender 4.5. Make sure you have [set up your Unity project](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) if you haven't already.

Here's a [video on the Blender process](https://www.youtube.com/watch?v=nNI5Bhhwfd4) using the uHeads mentioned above.

In this example, I will refer to Citrinne's head (uHead_c252) as the primary head and Corrin's head (uHead_c585) as the secondary head.

## Part 1: Obtaining the Base Game Models
First, download [AssetStudio](https://github.com/perfare/assetstudio). Then set the Unity version to 2020.3.18f1.
<br/><br/>
![Picture Guide](https://github.com/user-attachments/assets/06f5a5e9-aae0-4308-a320-2549b9d3d7f8)
<br/><br/>

Drop in the head you want to use as the primary head. In my case, uHead_c252. Then select the check mark for you uhead, then select "Model" -> Export selected objects (merge). Do this again for your secondary head in which you will take the ears from.
![Picture Guide](https://github.com/user-attachments/assets/a2b74ebb-cafc-4239-a490-7cc0f5c4a0a8)
<br/><br/>

## Part 2: Setting up Blender
Import both uHeads into a new blender project
![Picture Guide](https://github.com/user-attachments/assets/1c14be04-19a1-472f-8c43-baba71569bde)
<br><br>

Next, on the top right, go to "Blender File" and delete all animations associated with the heads.
![Picture Guide](https://github.com/user-attachments/assets/77f70e59-20d0-4b0f-bb08-91d95b714c9e)
<br><br>

You can delete the animations using the right click to bring up the "Outliner ID Data Overrides"
![Picture Guide](https://github.com/user-attachments/assets/b94b0200-8189-4739-bd4f-7e19d79797ad)
<br><br>

Then select select the primary uHead armature, go to Pose Mode, then go to Pose -> Clear Transform -> All. Go back to Object Mode, then do this again for your secondary head.
![Picture Guide](https://github.com/user-attachments/assets/8f17058b-87b5-46eb-92c0-3eb5b17f1f29)
<br><br>

## Part 3: Preparing the uHeads
Go back to Object Mode and hide the primary head. Then for the secondary head, delete the locator and all meshes except for the Face mesh.
![Picture Guide](https://github.com/user-attachments/assets/b960a07c-067d-4ec9-bc95-f89235b9396b)
<br><br>

Select the Face mesh and go to Edit Mode. Then press the `P` key and select "Loose Parts",
![Picture Guide](https://github.com/user-attachments/assets/f9effa0d-b23d-4d96-af12-7e81076b2371)
<br><br>

Go back to Object mode and delete all meshes in this secondary head except for the ears. Once you do that, select all the remaining ear meshes and combine with the `J` key.
![Picture Guide](https://github.com/user-attachments/assets/09252df8-6489-4b5b-9b2e-dafc0bb64c97)
<br><br>

Hide the secondary mesh for now and unhide the primary head. Go to the "meshHeadGP" locator and make sure it's position is x:0, y:-0.01, z:0
![Picture Guide](https://github.com/user-attachments/assets/20198e37-5f4c-4444-b831-1dd222ab9ade)
<br><br>

Then select all the primary meshes. You can use `Shift+Click` to select consecutive adjacent objects, and then `Cntrl+Click` to select non-adjacent objects. Once they are all selected, then the "meshHeadGP" and in an open space, `Cntrl+P` and select Object (Keep Transform)
![Picture Guide](https://github.com/user-attachments/assets/825a1635-d233-47fe-925d-8e3130842c15)
<br><br>

Now hide all of the primary meshes except the face mesh. Select the face, go to Edit Mode, then begin deleting all the vertices that make up the ears.
![Picture Guide](https://github.com/user-attachments/assets/e1b4d8b0-bbd8-4a4f-9aee-cf8478d34985)
![Picture Guide](https://github.com/user-attachments/assets/8c029944-7687-44c6-babb-3c498a02f618)
<br><br>

Once you finish, go to Object mode and make the secondary Face mesh visible. You are free to move around the ears to get them into the position you want. Tiki's ears, for example, may need to be moved outward so it doesn't clip through the head too much. Once you finish adjustments, select the secondary Face mesh, then `Cntrl+Click` the primary Face mesh, then in an open space, use `Cntrl+J` to merge them.
![Picture Guide](https://github.com/user-attachments/assets/1fe3e24d-cb32-4566-86a7-26bfeb59882a)
<br><br>

You can delete the secondary armature since it no longer has any use.
![Picture Guide](https://github.com/user-attachments/assets/b80ce188-c51f-4dd7-b243-afeb3b1708ac)
<br><br>

Next, select the newly combined Face mesh and go to Edit Mode and look around the ears. You may notice some gaps in between the ears and the head.
![Picture Guide](https://github.com/user-attachments/assets/062900d3-bc9e-48fc-b80d-94aafe6201ff)
<br><br>

Go to Viewport Shading: Wireframe (the wireframe circle icon) and select ear and head vertices that are close to each other. Then, press the `M` key and select a merge option. I recommend "At Center", but try the option that best works for you.
![Picture Guide](https://github.com/user-attachments/assets/d076218b-f10f-4c3c-88b0-37a91af69047)
![Picture Guide](https://github.com/user-attachments/assets/5d15522f-329c-4c13-8867-7506312d47d3)
![Picture Guide](https://github.com/user-attachments/assets/eb0804f4-5831-4c84-aa6a-29ab79aee6ff)
<br><br>

Once you finish, you can return to Viewport Shading: Solid and look around the head to make sure all gaps between the ears and head are covered.
![Picture Guide](https://github.com/user-attachments/assets/daa0a8b8-a0c9-435c-ace2-17b8204550c2)
![Picture Guide](https://github.com/user-attachments/assets/5d3e2658-ca7c-4054-95b2-f00bc67b5c24)
<br><br>

## Part 4: Assigning Vertex Groups
You may notice that some of the imported uhead objects are missing Vertex Groups. Every object needs certain vertex groups are else they'll be invisible in-game. The "EyeBrow", "EyeLash", and "Face" meshes should all have their Vertex Groups but depending on the uHead, "Eye", "EyeHL", and "Mucuous" may not. Below, you can see that the "Eye" mesh of uHead_c252 lacks vertex groups. You may skip some of the Vertex Group mesh sections below if your head comes with them already.
![Picture Guide](https://github.com/user-attachments/assets/f9621f19-12f6-48a3-9b1a-8ff9d834106e).
<br><br>

### Vertex Group: "Eye" mesh
In Object Mode, select the "Eye" mesh and then go to Edit Mode.
![Picture Guide](https://github.com/user-attachments/assets/147e9e2c-d142-4c29-90bb-9bcd12bafb7c)
<br><br>

When viewing the face from the front side, select the vertices of the eye on the left side of your view and select all the vertices that make up the inner circle. In the "Data" menu on the right side (the icon of the inverted green triangle), click the "+" icon in the Vertex Group section to create a new "Group". Rename this group to `r_eyeblack_jnt`, then click the "Assign" button. Why r? because this is the right eye, but we are viewing it from the front so it appears on the left.
> [!IMPORTANT]
>It is imperative that you click "Assign" after renaming the group! Otherwise, that part of the mesh will be invisible in game.

![Picture Guide](https://github.com/user-attachments/assets/0e138b9f-2199-47e0-a813-92f87dda1107)
![Picture Guide](https://github.com/user-attachments/assets/5ba949c1-8847-4230-bcc8-eea2d072efc4)
<br><br>

Next, get the vertices of the eye on the left side of your view that you didn't select last time (as pictured below) and create a new Group, rename it to `r_eyeball_jnt`, and click "Assign".
![Picture Guide](https://github.com/user-attachments/assets/b92f052e-e93c-4370-bb85-28c8bcf37cab)
<br><br>

Now for the eye on the right side of your screen, select all the vertices that make up the inner circle and assign a group to them called `l_eyeblack_jnt`.
![Picture Guide](https://github.com/user-attachments/assets/c99abf42-9992-4605-bf10-0f7702e10a76)
<br><br>

The vertices that make up the outer circles of the eye on the right side get assigned a group called `l_eyeball_jnt`.
![Picture Guide](https://github.com/user-attachments/assets/4b117a1a-a295-4252-94c7-9c93adf9c650)
<br><br>
