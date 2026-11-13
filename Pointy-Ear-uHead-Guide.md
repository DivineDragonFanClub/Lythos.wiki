This guide covers how to make edits to uHeads in Blender to make them have pointy ears, then how to work with them in Unity, then Fire Emblem Engage. In this example, I will be editing Citrinne's head (uHead_c252) to use Corrin's ears (uHead_c585). The following guide was done in Blender 4.5. Make sure you have [set up your Unity project](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) if you haven't already.

Here's a [video on the Blender and Unity process](https://www.youtube.com/watch?v=nNI5Bhhwfd4) using the uHeads mentioned above. It is also where a majority of the screenshots used in this guide are from.

In this example, I will refer to Citrinne's head (uHead_c252) as the primary head and Corrin's head (uHead_c585) as the secondary head. The head of the character with the purple hair in the image below is the result of this guide. The pointy eared Alear is the result of using Merrin's head (uHead_c452) as the primary head and Tiki's head (uHead_c560) as the secondary head.
![Picture Guide](https://github.com/user-attachments/assets/2c471a90-17f1-4c80-9bc7-8ee4b3c257af)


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
> [!NOTE]
> You can also separate the Face mesh by Loose Parts like what was done secondary head earlier if you want. Just remember to merge all the Face mesh assets back together again when you finish.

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

When viewing the face from the front side, select all the vertices that make up the inner circle of the eye on the left side of your screen. In the "Data" menu on the right side (the icon of the inverted green triangle), click the "+" icon in the Vertex Group section to create a new "Group". Rename this group to `r_eyeblack_jnt`, then click the "Assign" button. Why r? because this is the right eye, but we are viewing it from the front so it appears on the left.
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

### Vertex Group: "EyeHL" mesh
In Object Mode, select the "Eye" mesh and then go to Edit Mode. When viewing the face from the front side, select all the vertices of the eye on the left side of your screen. In the "Data" menu on the right side (the icon of the inverted green triangle), click the "+" icon in the Vertex Group section to create a new "Group". Rename this group to `r_eyeball_jnt`, then click the "Assign" button. Why r? because this is the right eye, but we are viewing it from the front so it appears on the left.
> [!IMPORTANT]
>It is imperative that you click "Assign" after renaming the group! Otherwise, that part of the mesh will be invisible in game. I reiterate this in case the "Eye" mesh section of this guide did not apply to the uHead you are working with.

![Picture Guide](https://github.com/user-attachments/assets/cbe3856b-d9f0-47dd-81e2-548cf8229cbd)
<br><br>

Now for the eye on the right side of your screen, select all the vertices of that eye and assign a group to them called `l_eyeball_jnt`.
![Picture Guide](https://github.com/user-attachments/assets/7f280732-d5c8-494d-be90-3ec55463c39e)
<br><br>

### Vertex Group: "Mucous" mesh
In Object Mode, select the "Mucuos" mesh, then go to Edit Mode, then press the `P` key in an open space to separate "By Loose Parts"
![Picture Guide](https://github.com/user-attachments/assets/25f79f2e-7e8b-403b-9045-451676a6416a)

Now `Shift+Click` all the meshes that make up the top part of the mouth. There are usually 7 or 6 different parts that make up the top mouth (Citrinne has 7 while Merrin has 6). Going into Wireframe view can make it easier to get the parts you need. Keep in mind that the tongue is considered the lower part of the mouth so don't accidentally click it here.
![Picture Guide](https://github.com/user-attachments/assets/055acb70-a1f3-4fed-b399-9a2d757be55c)
<br><br>

When you think you have all of the top mouth pieces selected, you can move them with the `G` key to check your work. When you finish, `Cntrl+Z` to move it back to into place. 
![Picture Guide](https://github.com/user-attachments/assets/4369dc37-e3a6-48fa-a397-a6c403019ebe)
![Picture Guide](https://github.com/user-attachments/assets/4dc1b67d-b090-4ec2-8925-fbc9543718a5)
<br><br>

Then, combine all the top mouth meshes with the `J` key in an open area.
![Picture Guide](https://github.com/user-attachments/assets/fb1c4ee8-4fe5-49b6-ba8a-29ee3acbc810)
<br><br>

Likewise, combine all the bottom mouth part meshes into their own mesh.
![Picture Guide](https://github.com/user-attachments/assets/13e72330-552e-4dba-befd-6ebcf538628e)
![Picture Guide](https://github.com/user-attachments/assets/c3b033eb-9201-47a1-9d9c-919a17c9a2b6)
<br><br>

Select the top mouth mesh and go to Edit Mode. Make sure all the vertices of this top mouth mesh are selected, which they should be, and create a Vertex Group and name it to `c_toothUp_jnt`, then click "Assign".
> [!IMPORTANT]
>Again, don't forget to click "Assign"!
![Picture Guide](https://github.com/user-attachments/assets/88c2c99b-ac56-4d16-b3c7-bda851719535)
<br><br>

Then go to Object Mode so you can select the bottom mouth mesh. Back to Edit Mode, create a Vertex Group, name it to `c_toothLow_jnt`, then click "Assign"
![Picture Guide](https://github.com/user-attachments/assets/1c56eaa9-253a-4069-9b18-b8fd9efc876d)
<br><br>

Back to Object Mode, select both mouth meshes and then in an open space, press with the `J` key in an open area to merge them. Then rename the mouth to make sure there are no trailing numbers (so in the case of Citrinne's head, "Mucuous_c252")
![Picture Guide](https://github.com/user-attachments/assets/94ffbcab-430f-41af-a9cc-db81ff60a012)
![Picture Guide](https://github.com/user-attachments/assets/72a68d0a-2fd2-457e-aac2-65089154a408)
<br><br>

Here's a recap on the Vertex Groups<br>
Eye (center) - l_eyeblack_jnt / r_eyeblack_jnt<br>
Eye (outside) -	l_eyeball_jnt  / r_eyeball_jnt<br>
EyeHL - l_eyeball_jnt  / r_eyeball_jnt<br>
Mucous - c_toothUp_jnt   / c_toothLow_jnt<br>
<br><br>

Then, export the blender project in FBX form at 0.01 scale. Congratulations! You finished the Blender section. Next is the Unity side of the guide.
![Picture Guide](https://github.com/user-attachments/assets/c4173ca6-1b98-44bc-8c32-1c039a1b9b08)
<br><br>

## Part 5: Preparing the uHead's directory and materials in Unity
Using the [Divine Dragon tool](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding), import the primary and secondary heads. This will allow you to reuse their textures and materials easily.
![Picture Guide](https://github.com/user-attachments/assets/df8d3b75-25c9-4c6d-a583-dad713513dc8)
<br><br>

> [!IMPORTANT]
> When the dumped models and their files import, be sure to set their Compression to "Low Quality". This will not affect the textures at all (most of the time) but will greatly reduce the storage space of the final model, ultimately allowing it to run smoother in game.
![Picture Guide](https://github.com/user-attachments/assets/08eeaea2-0eee-4e66-9d51-f192c458144d)

Import your FBX into an organized section of the Assets folder (in my case, Assets/Imported Assets/Azalea Head), then drag the FBX to the hierarchy on the top left side
![Picture Guide](https://github.com/user-attachments/assets/da530bf1-c4db-4935-b094-84e789670dce)
<br><br>

At "Assets/Share/Assessables/Unit/Model/uHead", create the folder for your uHead. In my case, I'll name it "c2000" for the head uHead_c2000".
> [!WARNING]
> It is recommended to use a name that you believe no one else will use in their mods or else naming conflicts may arise! c2000 can easily be conflicted with, so some of my newer heads use more unique folder/head names like "cFSN4010" for "uHead_cFSN4010".

![Picture Guide](https://github.com/user-attachments/assets/3a0994cb-1436-4b0d-a5a5-f7cd97cc37f8)
<br><br>

Within that folder, create a folder called "Prefabs".
![Picture Guide](https://github.com/user-attachments/assets/09a64247-8b9a-4957-a049-91865be8dae7)
<br><br>

Now go to the Prefabs folder of the primary head you dumped earlier (in my case, "c252/Prefabs"), can copy the Resources folder by selecting it and pressing `Cntrl+D` to duplicate it (in my case, "uHead_c252_Resources").
![Picture Guide](https://github.com/user-attachments/assets/e6015572-3cb9-4af1-9604-29868b1c8685)
<br><br>

Then drag the duplicated resource folder to the Prefabs you made for your custom head. Rename the numerical value to what your head should have and remove the appended 1 (so I would change "uHead_c252_Resources 1" to "uHead_c2000_Resources")
![Picture Guide](https://github.com/user-attachments/assets/6cf0b9c6-9ec6-449f-a8eb-570b8df755a2)
![Picture Guide](https://github.com/user-attachments/assets/994b7630-65e7-4d3f-81d9-01b15d8055ce)
<br><br>

In the hierarchy, rename your custom head (so I would change it to uHead_c2000)
![Picture Guide](https://github.com/user-attachments/assets/6c597a72-0ecb-46cc-ab09-201a7b5646ab)
<br><br>

Drag the head from the hierarchy into your Prefabs folder, and you'll be asked to make a Prefab. Select "Original Prefab".
![Picture Guide](https://github.com/user-attachments/assets/073da147-ee08-4a8f-a56c-0f837a2e26d8)
<br><br>

If you set this part up correctly, then the bottom most recent console message should say that the UHeadFixer applied.
![Picture Guide](https://github.com/user-attachments/assets/227a513b-70f6-4b2a-b8b2-c90acdc3d1ae)
<br><br>

Now go to the resources folder and to the "Material" folder. All the materials from the primary head will be here.
![Picture Guide](https://github.com/user-attachments/assets/773e4a57-bf34-4331-8dca-32766b2387c5)
<br><br>

Then go back to the Prefabs folder and double click the custom head prefab to enter this screen with the head and a blue background.
![Picture Guide](https://github.com/user-attachments/assets/5064246c-aa71-4acc-89c8-2938966c31d8)
![Picture Guide](https://github.com/user-attachments/assets/6345d1c8-d0e8-4a49-8edd-9b275d8bb248)
<br><br>

Select all the meshes and enable "Update When Offscreen" to prevent the head from offloading under certain cricumstances.
![Picture Guide](https://github.com/user-attachments/assets/b8e82ded-41e8-4e30-80ee-0f8cf306ef95)
<br><br>

Next, apply all the material values. I'm looking at the copied material of "MtColor" which uses the "CharaStandard" shader. Click the three dots at the top of the material then select "Copy Material Properties".
![Picture Guide](https://github.com/user-attachments/assets/9aced09e-8081-4777-9f1d-561b69a46ddc)
![Picture Guide](https://github.com/user-attachments/assets/ba8f7b50-1cb9-47f8-9c57-08308e330ab9)
<br><br>

Then go to the MtColor on your custom head and apply the same shader. So I apply CharaStandard to my MtColor material. Then you can click the three dots of the custom material and select "Paste Material Properties"
![Picture Guide](https://github.com/user-attachments/assets/6a15350f-ee5c-41a1-96bb-924df8ffb688)
![Picture Guide](https://github.com/user-attachments/assets/075f2de5-621d-43ab-bd71-497afaef74f0)
![Picture Guide](https://github.com/user-attachments/assets/088d5f91-e149-4134-b8fd-404b4c33df0a)
<br><br>

Do the same process for the four other materials. For MtSkin, you will see a MtSkin and MtSkin.001. Use the base MtSkin material values for both of these for now. After copying all the materials values over, the custom head will resemble the primary head based it was off of (aside from the eye highlights which will be fixed in a moment). You can see [11:25](https://youtu.be/nNI5Bhhwfd4?t=695) of the video guide to see all the other materials applied.
![Picture Guide](https://github.com/user-attachments/assets/8c427eab-49fa-47eb-bbe0-e58ae066b416)
<br><br>

To fix the ear shading, select the Multi Map of MtSkin.001 and select the MultiMap for the secondary base head (in my case, uHead_c585.
![Picture Guide](https://github.com/user-attachments/assets/3dc56fce-3a0e-461e-b34a-81efb1febea8)
![Picture Guide](https://github.com/user-attachments/assets/5407bd71-d0f2-4f43-ac56-99053b8e4763)
<br><br>

To fix the eye highlights, select the EyeHL and expand the MtHLEye material and scroll down. Set the Render Queue value to 2471. The Eye Highlights should appear.
![Picture Guide](https://github.com/user-attachments/assets/055880a7-1e9e-4dd4-b3fe-880edee2b061)
![Picture Guide](https://github.com/user-attachments/assets/95b8be57-7333-4863-8529-ed6b2564357c)
![Picture Guide](https://github.com/user-attachments/assets/f098e4b5-3501-416a-bcee-38d8319335ee)
<br><br>

## Part 6: Assigning Controllers to the uHead
Go to the primary head's prefab and look at its components in the Inspector on the right. First, do "Copy Component" on the "Animator"
![Picture Guide](https://github.com/user-attachments/assets/1985994d-8023-4c5b-a630-20f035ba826c)
<br><br>

Go to your custom head, add the "Animator" onto it, and select "Paste Component Values" onto it.
![Picture Guide](https://github.com/user-attachments/assets/5c2af4c4-42d0-4bfc-933c-fafe04359077)
![Picture Guide](https://github.com/user-attachments/assets/ed29f631-0471-4a4b-8622-c96672300a7e)
<br><br>

Do this same process for the "Event Character Mouth Controller", "Look at IK Rotation Limit_Bridge", and "Look At IK". You can see [14:39](https://youtu.be/nNI5Bhhwfd4?t=879) of the video guide for these parts.
<br><br>

Next, while the components of your custom head are still in the Inspector on the right, double click the custom head prefab. The c_root_jnt, l_eyeball, and r_eyeball of the primary head are still here so you need to replace them with your custom head's equivalent. Just drag them over from the heierarchy on the left to replace them.
![Picture Guide](https://github.com/user-attachments/assets/ca322614-d7cf-49b0-b704-bcffc342c212)
<br><br>

Now, go to the primary head's l_eyeball_jnt and select "Copy Component" on the Rotation Limit Spline.
![Picture Guide](https://github.com/user-attachments/assets/1903f70e-b74a-4f08-ad5d-26b619065e9f)
<br><br>

Then go to your custom head's l_eyeball_jnt and create a Rotation Limit Spline, then "Paste Component Values".
![Picture Guide](https://github.com/user-attachments/assets/1b5daba3-d545-409e-bf80-57d84b8b6d7b)
![Picture Guide](https://github.com/user-attachments/assets/d4b82b5c-597b-452f-8ff2-02bbcea00750)
<br><br>


>Do the same process for r_eyeball_jnt. This also needs its proper Rotation Limit Spline.
![Picture Guide](https://github.com/user-attachments/assets/ff4e024f-edd6-4afd-948b-5af2b3418204)
<br><br>

## Part 7: Setting the Addressable and building the project
Trim the addressable of the custom head so it starts with "Unit" and ends with the custom head name (no ".prefab" extension)
![Picture Guide](https://github.com/user-attachments/assets/8fb6dbfe-d484-4cfb-b954-0d158ad319ef)
<br><br>

Now you can test it out in game. Congratulations, you did it!
![Picture Guide](https://github.com/user-attachments/assets/4f0829db-fd2c-42af-a889-b457561467f6)
<br><br>
One more thing I'd recommend is to temporarily put the custom head over an existing character and watching a dialogue scene to make sure the mouth and eyes move properly.
![Picture Guide](https://github.com/user-attachments/assets/2a41463e-3c99-4a75-939f-5c0398e48357)