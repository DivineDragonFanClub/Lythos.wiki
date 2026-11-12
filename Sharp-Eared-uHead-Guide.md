This guide covers how to make edits to uHeads in Blender to later be imported into Unity, then Fire Emblem Engage. In this example, I will be editing Citrinne's head (uHead_c252) to use Corrin's ears (uHead_c585). The following guide was done in Blender 4.5. Make sure you have [set up your Unity project](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Unity-for-Engage-modding) if you haven't already.

Here's a [video on the Blender process](https://www.youtube.com/watch?v=nNI5Bhhwfd4) using the uHeads mentioned above.

## Obtaining the Base Game Models
First, download [AssetStudio](https://github.com/perfare/assetstudio). Then set the Unity version to 2020.3.18f1.
<br/><br/>
![Picture Guide](https://github.com/user-attachments/assets/06f5a5e9-aae0-4308-a320-2549b9d3d7f8)
Drop in the head you want to use as a basis. In my case, uHead_c252.
<br/><br/>
Select the check mark for you uhead, then select "Model" -> Export selected objects (merge)
![Picture Guide](https://github.com/user-attachments/assets/a2b74ebb-cafc-4239-a490-7cc0f5c4a0a8)
<br/><br/>

## Part 1: Preparing the uHeads
Import both uHeads into a new blender project
![Picture Guide](https://github.com/user-attachments/assets/1c14be04-19a1-472f-8c43-baba71569bde)
<br><br>
Next, on the top right, go to "Blender File" and delete all animations associated with the heads.
![Picture Guide](https://github.com/user-attachments/assets/77f70e59-20d0-4b0f-bb08-91d95b714c9e)
<br><br>
You can delete the animations using the right click to bring up the "Outliner ID Data Overrides"
![Picture Guide](https://github.com/user-attachments/assets/b94b0200-8189-4739-bd4f-7e19d79797ad)
