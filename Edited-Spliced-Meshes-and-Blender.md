 # Debugging your edited/spliced mesh (and doing it right!)

> [!NOTE]  
> The reason so much work is required to "fix" a model after it goes through blender is because _FBX and Blender DO NOT PLAY NICE._ FBX is a proprietary format owned by Autodesk. Because Blender is a free, open-source software, they cannot use the official tools to import/export (as per Autodesk's EULA) and had to make their own ghetto versions via reverse engineering. [More on that here](https://code.blender.org/2013/08/fbx-binary-file-format-specification/), though this isn't relevant to modding. 

# Exporting properly via AssetStudio

When exporting a model FBX from AssetStudio, ensure that you only check the `meshGP` and `c_trans` boxes before selecting `export selected (merged)`, and that `all nodes cast to bone` is selected in the `export options`. Otherwise, you will end up with extra hierarchy (in terms of the former) or imploded armature (in terms of the latter) that will cause annoying issues you will spend long hours debugging. 

![hierarchy1](https://github.com/user-attachments/assets/94becef7-2369-47bc-9f64-2ebbaafb773d)

`Proper hierarchy`

![image](https://github.com/user-attachments/assets/42466339-2528-4b67-8edd-bd789191b1e7)

`Improper hierarchy (courtesy of Heritor)`

# I didn't listen and/or exported before reading this page, and I'm too deep to start over!

Lucky for you, it can still be fixed. Go into the `Modeling` tab of Blender, and select the `c_trans` bone. select the `bone` icon on the left sidebar of the information tab below the hierarchy.

![ctrans](https://github.com/user-attachments/assets/d3939df3-b828-4bee-a566-edfa84591e46)

hit the `X` to the right of the `Parent` field, and then select the other remaining hierarchy under the armature. Move your mouse onto the viewport (where the model is displayed) and press the `X` key, and then click `bones`. This should normalize your hierarchy.

> [!NOTE]
> You will have to create an `empty` named `meshGP` in Unity and parent the mesh/es under it via right-clicking the root and selecting `prefab` and then `unpack`. 

# The Unity bit

With your kitbashed hierarchy exported as an `FBX` from Blender, import it into Unity and drop it into the sidebar. Right click the `root` (the highest in the hierarchy) and select `prefab` and then `unpack`. 

![prefab](https://github.com/user-attachments/assets/6271e3bc-fec2-4439-9886-50ae8838135f)

Create an `empty` named `meshGP` since we deleted the one from before. Put it on the same hierarchy level as `c_trans`. Then, ctrl+click your mesh/es and put them under the `meshGP`.

![meshgp](https://github.com/user-attachments/assets/73b3e2dc-878e-4eeb-9a75-b199cc0998a6)

(click and drag them into `meshgp` from here)

Then, unhook your second highest gameobject -- called Armature in these screenshots, though it may differ for you -- and put it at the highest hierarchy by itself. Then delete the previous highest gameobject, leaving you with only `gameobject > meshgp and ctrans`. Rename this new highest gameobject to what you wish to call your final bundle.

![bundle](https://github.com/user-attachments/assets/d961cca3-b6f0-4c6a-8e95-8baa79ce98bf)

You should now be able to proceed with setting up a Unity export as normal.