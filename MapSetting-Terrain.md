This page will go through the process of setting up your map floor terrain & its heightmaps, and an introduction to Unity's Layers system.
> [!IMPORTANT]
> You can do this!

Map terrain can be reasonably broken up into a few different pieces.
1. The bmap (tilemap) terrain, the *zoomed out* view.
2. The combat terrain, the *zoomed in* view.
3. The heightmaps, which are the collision parameters for both maps. These typically just use the floor models themselves.

For the bmap collision, it handles things like your cursor height for that particular tile. For the combat collision, it makes sure the units are always properly using the terrain as a floor and preventing any clipping with their feet, etc.

We'll cover getting the model itself set up first.

Getting the Map Models
---
Before we start, it's important to note that Divine Ripper dumps any models related to maps as `.asset` files. These *cannot* be reused by us when creating a map, as the format causes a whole host of problems particularly pertaining to lighting. 

We're going to be using [AssetStudio](https://github.com/BadAtGames26/AssetStudio/releases) to dump the map floor models as `.fbx` files instead, which *can* be used. Open the executable and grab the original map file you dumped with Divine Ripper before from your RomFS dump so you can examine it in AssetStudio. Tick one of the two `Mesh_00` files under MapSetting > Terrain_Near.

<img width="482" height="146" alt="dump" src="https://github.com/user-attachments/assets/63a8b334-52ff-4e5d-90d4-55ae568392df" />

These are the floor models. Go to the top bar of AssetStudio and select `Model` and then `Export selected objects (split)`. 

<img width="426" height="142" alt="ASSETstudio" src="https://github.com/user-attachments/assets/2b467662-d3b7-464b-9f54-fd73d95b689c" />

> [!NOTE]
> You may get some texture files as a byproduct of this. The textures that Divine Ripper dumps are actually perfectly usable, so the ones created here can be safely deleted.

Put the first mesh somewhere convenient inside of your project, and make sure you are able to keep track of which one it was, Bmap or Combat, either by making a folder name or some other method. Then export the other one the same way. You should now have two separate fbx files. If your map has a `Terrain_Middle` or `Terrain_Far`, go ahead and grab that too.

<img width="490" height="66" alt="middle" src="https://github.com/user-attachments/assets/c29d6a3e-d907-4ec1-a794-185f8927b938" />

`Terrain_Middle` and `Terrain_Far` should only have a combat view version.

Now that you have your ripped fbx map floors, you can start actually using them.

Terrain
---
Terrain is typically broken up into `Terrain_Near`, `Terrain_Far`, and/or occasionally `Terrain_Middle`.

`Terrain_Near` is the main focus here, as `Terrain_Middle` and `Terrain_Far` typically use an additional, bigger model that serves to make sure the distant horizon isn't simply empty space. We'll handle that afterward.

Create an Empty under MapSetting and name it `Terrain_Near`. Add its scripts and components just like we did for MapSetting. You're going to be introduced to a new interesting one here, `LOD Group`. More on that in a minute, so just add it for now. 

> [!NOTE]
> The Map Object script is incredibly versatile, so you will see it used a lot in various different applications.

Then add two more further Empties under `Terrain_Near` called `Bmap` and `Combat`. Your dump might have some additional hierarchy in between one or more of these parts. You can replicate it or not, it should not affect the outcome. 

Then add two *more* Empties, one each under `Bmap` and `Combat` both called `Mesh_00`.

> [!WARNING]
> A lot of things are not name-sensitive, but it's probably good practice to follow convention regardless.

<img width="488" height="132" alt="hierarchy" src="https://github.com/user-attachments/assets/f13852d7-8534-4efe-a7cf-10032506de90" />

Start reconstructing the components on both of these `Mesh_00` objects in order to match your dump, using the fbx files you ripped earlier for both the `Mesh Filter` and `Mesh Collider` components. Make sure to grab your TerrainPaint data from your dump for the component.

Next, you can set up the materials. By dragging a material asset from your project files onto an object in the SceneView hierarchy, you can assign that material to that object. You can grab the materials from, you guessed it, your dumped map, as well as the textures the materials are associated with. As usual, try to match the directories as much as possible. You should eventually end up with a nicely textured floor.

<img width="1262" height="830" alt="floor" src="https://github.com/user-attachments/assets/d9714354-ffb4-4e5a-8e27-ef51a90bc342" />

Go ahead and set up your `LOD Group` under `Terrain_Near`. LOD stands for "Level of Detail" and helps the game decide what to load and when in order to save on resources. In order to add a new LOD to the LOD group, simply right click on the bar and select `Insert before`. You should attempt to replicate the vanilla map's LOD grouping percentages as closely as possible, though you don't need to be perfect.

<img width="594" height="264" alt="lod" src="https://github.com/user-attachments/assets/078f088c-0673-4132-aa37-e97d6e624e69" />

You can add an object to a LOD level by dragging it from the side bar into that LOD level, or simply adding a renderer in the component (though once you get a lot of objects, things can get quite difficult to sift through!)

Once that is set up, you can go ahead and add your `Terrain_Middle` or `Terrain_Far` the same way as before and setting *its* LOD component too, giving you the whole layout.

> [!IMPORTANT]
> You can click the three dots next to a component on an object and `Copy Component`. Then you can go to a different object and `Paste Component as New.` This could save you some time copying your LOD percentages over, though keep in mind you'll have to clear the objects set to each one out and replace them!

<img width="334" height="168" alt="middle2" src="https://github.com/user-attachments/assets/9742ec04-7804-4ae4-b577-a135ce937909" />

<img width="1430" height="890" alt="middle3" src="https://github.com/user-attachments/assets/1712e92f-46d6-4f05-a2b4-ed14423edf35" />

Now that that's done, there's one more thing to do before moving on to heightmaps, and that is *setting the layers.* Engage uses the layer the map object is set to to help decide what it should load on. 

In the top right of an object, there should be a `Layer` dropdown. For `Bmap`, go ahead and set that to `Map_Low`, and for `Combat`, set it to `Map_Detail`.

<img width="606" height="90" alt="bmap" src="https://github.com/user-attachments/assets/39fb1247-5d17-44d8-a2c5-4657e1291d84" />

This is a good rule of thumb for most model objects, though it's always recommended to check the dumped map to see how it's done there. Layers are very important. Typically, if you're confused about something to do with layers, the dumped map will have the answer. 

Heightmaps
---
Heightmaps, as stated before, are basically the collision detectors for the floor itself. It tells the game how to place unit models, how to move along varying heights on the floor, and how low the camera can go, among other things. Implementing this is roughly the same as the floor models themselves. Create an empty in `Terrain_Near` named `HeightMap`. Set its Layer to the proper `Height_Over` Layer.

<img width="254" height="70" alt="heightmap1" src="https://github.com/user-attachments/assets/c6e3bcea-88f8-47ee-9c37-33eab0c9d4ab" />

Add 2 more empties, `Bmap` and `Combat`. Add `Mesh_00` empties to both of *these* similar to the `Bmap` and `Combat` you created earlier. Double check their `Height_x` Layers in order to be sure you have them proper, including any empties that remain `Default`.

<img width="224" height="80" alt="hieghtmap2" src="https://github.com/user-attachments/assets/9a82c55c-3a76-442a-981d-164e1a2a89b3" />

Now start adding the components, including the terrain paint getter. You can use the same mesh used for the `Bmap` and `Combat` meshes prior here to create a collider. 

<img width="602" height="528" alt="heightmap2" src="https://github.com/user-attachments/assets/ff156ba7-ddcc-4d3c-9de6-16157718cd8c" />
<img width="1600" height="950" alt="heightmap3" src="https://github.com/user-attachments/assets/248dd565-bcb9-4b6c-980e-48b5b14a72e7" />

Once you've done this for both parts of `Terrain_Near`'s heightmap part, you're done with this section! Move to [CameraSet](https://github.com/DivineDragonFanClub/Lythos/wiki/CameraSet) for the last step before you have a bare minimum
exportable map! You're almost there!

> [!NOTE]
> If you want to focus more on aesthetics a bit before moving on, check out TerrainPaint for a breakdown on how the combatview floor texturing works.