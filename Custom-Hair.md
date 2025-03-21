# Preparing your model (Vanilla model)
To edit a hair model from Engage, you will need to use ( AssetStudio ) to get the model from the game's files. If you are importing hair from another game or creating hair from scratch, start [here](https://github.com/Raytwo/Cobalt/wiki/Custom-Hair#preparing-your-model-external-model).

Make sure to specify the Unity version Engage uses, which is `2020.3.18f1`. Depending on which version of AssetStudio you are using, this may already be set for you.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20124717.png)

In `Export Options`, locate the option called **"Export all UVs as diffuse maps"**. Export the model twice: once with this option enabled, and once with it disabled. 

![](https://github.com/kamui1999/Images/blob/main/Sin%20t%C3%ADtulo-1.png)

Then, open Blender and import both models. One of them should come only 1 UV map, but with vertex colors, and the other with both UV maps, but without vertex colors.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20130711.png)

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20130841.png)

Next, transfer the vertex colors to the model that has both UV maps. First, select the mesh to copy to, and then select the mesh to copy from, as shown in the image below.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20134726.png)

Then press **"F3"** in the Viewport in Object Mode and select the option **"Transfer Mesh Data"**, and then **"Colors"**

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20131354.png)

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20131403.png)

And with this, you should have set a vanilla hair model with all the properties needed for it to work in the game.

# Preparing your model (External model)
If you are going to work with hair that's not from Engage, you will need this "[Blender Template](https://github.com/kamui1999/Hair-Blender-Template/blob/main/Hair_Template.rar)". 

In the Blender project, you will find a head model. You will need to adjust your hair model to fit over it. For example, here, I've adjusted Yunaka's twintails to match the head shape.

![](https://github.com/kamui1999/Images/blob/main/Captura%20de%20pantalla%202025-01-11%20152717.png)

# Vertex Colors
These are the colors Engage uses for various purposes.

## Red Vertex Colors
This color is used for outlines. The bigger the red values are, the thicker the outlines will be. I recommend using `0.42` in the red channel as shown in the image below, since it is the average value for outlines found in the game.

![](https://github.com/kamui1999/Images/blob/main/Sin%20t%C3%ADtulo-2.png)

## Green Vertex Colors
Green is used for the intensity of the `Gradation Color`, which means the stronger the green value, the more the gradation color will be seen in that area. I recommend using the values shown in the image below.


![Sin título-3](https://github.com/user-attachments/assets/cc5daffb-8580-4dce-9efa-558729883419)


## Blue Vertex Colors
Blue is used for Engage hair gradients, which means the higher the blue value, the stronger the Engage gradient color will be. I recommend using the values shown in the image below.

![](https://github.com/kamui1999/Images/blob/main/Sin%20t%C3%ADtulo-4.png)


# Multi Texture
A multi texture is what the game uses for its illumination.
1. Red (Roughness)
2. Green (Metal)
3. Blue (Ambient Occlusion)

Every hair from the game uses the same multi texture, so you will need to work with the same texture added in the "Blender Template".


![Sin título-5](https://github.com/user-attachments/assets/ec989af9-51d7-4e63-9172-777f60d768aa)


To properly add this multi texture on your hair, I recommend following these steps:

1. Go to the "UV Editing" Workspace.
2. Select the hair model in "Edit Mode", and make sure you have "UV0" selected first, and then select all the hair with "A" on the keyboard. 
3. Select "UV" and then the option "Project from view"


![Sin título-6](https://github.com/user-attachments/assets/4a1785b8-50fb-49be-8fec-b2f8051efc54)


If all the previous steps were followed correctly, you should see the new UV Map on the multi image. Next, reduce the scale of the hair UV Map and leave it the pink part of the image.


![Captura de pantalla 2025-01-14 144010](https://github.com/user-attachments/assets/1bcea4d0-b048-456e-bed8-07ef49ac4bbd)


![Captura de pantalla 2025-01-14 144031](https://github.com/user-attachments/assets/41870aec-04e0-4816-9da8-f27ae3bac7ec)


Then, manually select all the faces that will act as the dark lines of the hair, and place them in the red zone of the Multi texture.


![Captura de pantalla 2025-01-14 144251](https://github.com/user-attachments/assets/71cd48bb-fcb2-4ebf-9747-55ed280b0369)


![Captura de pantalla 2025-01-14 144302](https://github.com/user-attachments/assets/b74bf209-7bff-4e7c-b03f-2576d2625a09)


# Angel Ring

The "Angel Ring" refers to the white areas in hair models that simulate light reflection.

![Sin título-7](https://github.com/user-attachments/assets/b3031d57-b69a-4fee-92dd-069ca056acfd)

## Adding the Angel Ring to your hair.
To properly add the Angel Ring, I recommend following these steps:

1. Separate the hair model into separate meshes first. (This is highly recommended for better results.)

### Example:

I'll divide this hair in 5 parts to apply the Angel Ring Individually for each one.

![Sin título-5](https://github.com/user-attachments/assets/1959ead9-3237-4544-8bd0-c30c52aeb368)

2. Make sure you have the front of that part of the mesh looking directly to the camera.
3. Then will need to go to the "UV Editing" Workspace. 
4. Select the hair in "Edit Mode", make sure you have "UV1" selected first, and then select all the hair with "A" on the keyboard. 
5. Select "UV" and then the option "Project from view"


![Sin título-8](https://github.com/user-attachments/assets/83f540c5-ad80-4b19-8c46-3ddbbd39a4c6)


If all the previous steps were followed correctly, you should see the new UV Map on the Angel Ring image.


![Captura de pantalla 2025-01-20 134002](https://github.com/user-attachments/assets/360e3f16-e98f-45ff-8067-5aece5c85b39)


Next, move the UV coordinates around the image for how you want the Angel Ring to look like on the mesh. You can also change the scale of it if you want it to be bigger or smaller.


![Captura de pantalla 2025-01-20 134021](https://github.com/user-attachments/assets/609b91a9-3bb5-4430-887f-30b3c73fe6e2)


You must do the same process for every part of your hair model


# Adding Physics (Springbones) to your hair 
To add physics to your hair, follow this [Guide](https://github.com/Raytwo/Cobalt/wiki/Spring-bones).


# Getting ready your model in Unity.

1. Before exporting your hair, make sure your material is called "MtHair". The game requires it to be this name.
2. Export your model as "FBX" at scale "0.01"

![Captura de pantalla 2025-01-20 144516](https://github.com/user-attachments/assets/efcf2160-19c9-4b83-8694-06850c3f55c5)

3. In Unity, drag and drop your .fbx model into the Assets folder.

![image](https://github.com/user-attachments/assets/8c944e9d-5065-4ad2-9a49-1026390599e5)

4. Drag the newly imported .fbx into the Scene Hierarchy.

![image](https://github.com/user-attachments/assets/f2f25b28-f124-4d14-aac9-07f63a2db447)

5. Select your Hair mesh and tick the checkbox for **Update When Offscreen** in the Inspecter under **Skinned Mesh Renderer**.

![image](https://github.com/user-attachments/assets/a58b0310-81de-4922-826a-e4a8a0c6c178)
![image](https://github.com/user-attachments/assets/59a2f381-260d-4704-ba7f-6b9951c0e00a)


2. In mesh settings, select this option.

![Sin título-9](https://github.com/user-attachments/assets/1eef002f-86c8-488f-8457-f593146e0dec)

3. Set up the properties from your hair mesh to your liking..

4. Make your bundle "Addressable" with this path.

![Captura de pantalla 2025-01-20 145214](https://github.com/user-attachments/assets/6fc09ef5-a393-485c-be93-725f838e6939)

Warning: `Hair099a` is just an example. You must change it to another name that does not exist already in the game.

5. Finally, once your bundle is "Addressable" go to the "Divine Dragon" window and pick "Build Addressables".