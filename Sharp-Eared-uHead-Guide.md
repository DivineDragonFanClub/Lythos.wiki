This guide covers how to make edits to uHeads in Blender to later be imported into Unity, then Fire Emblem Engage. In this example, I will be editing Citrinne's head (uHead_c252) to use Corrin's ears (uHead_c585). The following guide was done in Blender 4.5. Make sure you have [set up your Unity project](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) if you haven't already.

Here's a [video on the Blender process](https://www.youtube.com/watch?v=nNI5Bhhwfd4) using the uHeads mentioned above.

In this example, I will refer to Citrinne's head (uHead_c252) as the primary head and Corrin's head (uHead_c585) as the secondary head.

## Obtaining the Base Game Models
First, download [AssetStudio](https://github.com/perfare/assetstudio). Then set the Unity version to 2020.3.18f1.
<br/><br/>
![Picture Guide](https://github.com/user-attachments/assets/06f5a5e9-aae0-4308-a320-2549b9d3d7f8)
<br/><br/>

Drop in the head you want to use as the primary head. In my case, uHead_c252. Then select the check mark for you uhead, then select "Model" -> Export selected objects (merge). Do this again for your secondary head in which you will take the ears from.
![Picture Guide](https://github.com/user-attachments/assets/a2b74ebb-cafc-4239-a490-7cc0f5c4a0a8)
<br/><br/>

## Part 1: Setting up Blender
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

## Part 2: Preparing the uHeads
Go back to Object Mode. Then for the secondary head, delete the locator and all meshes except for the Face mesh.
![Picture Guide](https://github.com/user-attachments/assets/b960a07c-067d-4ec9-bc95-f89235b9396b)
<br><br>

Select the Face mesh and go to Edit Mode. Then press the `P` key and select "Loose Parts"
![Picture Guide](https://github.com/user-attachments/assets/f9effa0d-b23d-4d96-af12-7e81076b2371)
