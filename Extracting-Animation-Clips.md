This guide assumes you have a dump of your game, some knowledge of how animations work in Engage, and that you have your Engage Unity template project set up

### Installing and setting up AssetRipper
1. Download the latest release of [AssetRipper](https://github.com/AssetRipper/AssetRipper) and run it.
2. Go to File -> Settings
3. Set the `Default Version` to `2020.3.18f1`. This is the Unity version that Engage uses.
4. Scroll down, check `Save Settings to Disk`.
5. Click "Save".

### Setting up your files (Broad approach)
You should only attempt them if you have enough disk space and a powerful enough computer. 
This rips _all_ the animations and models for the game.
1. Locate the `fe_assets_unit/anim`, `fe_assets_effects` folders.
1b. Include the files in `fe_assets_unit/model/urig`. Without this step, your exported animations will have strange bone names. (TBD: should we include a head as well, for head animations?)
1c. Optionally include your `fe_assets_unit/model` folder. Note that if you do, this can take a while, so you should only include models you care about.
2. Copy the folders and their contents to a new folder.
3. Continue with "Ripping the animations" below.
4. If this causes issues with your machine, consider the targeted approach instead.

### Setting up your files (Targeted approach)
You should do this if you're lower on storage space or compute power, or just like having a deeper understanding of what you're doing.
1. Locate the animations you want to extract.
2. Use the [catalog bundle tool](https://github.com/Raytwo/catalog_bundle_tool) and figure out what its dependencies are. For some animations, like an idle animation, there may be none. For a critical animation, there can be quite a few.
3. Prepare a new folder and copy your animations and dependency bundles in there.
4. Include the associated rigs for your model. For example, for female sword master, you'll need `urig_humnf1`. Without this step, your exported animations will have strange bone names. 
5. Continue with "Ripping the animations" below.

### Ripping the animation clips
1. Have AssetRipper open that folder.
2. Then, Export -> Export All Files.
3. Make a new destination folder and then provide its path to AssetRipper.
4. Choose the `Export Unity Project` option
5. Once the export finishes, your animation clips and their dependencies will be in the Asset/Share folder of the exported project.
6. You can then move those animation clips along with their dependencies, into your Engage unity project. Do this with your file explorer, and make sure you include the assets along with their meta files. The meta files are required to make sure the dependencies resolve correctly.

Now you should be able to see your animation clips in Unity.

### Building your animation clips for Engage
1. Set the addressables for all the dependencies and your animation clips
2. Build with the Divine Dragon Builder.
3. Remember to delete any dependencies that you don't actually want to patch. 

### Exporting animations from Unity
You can use the Unity package `FBX Exporter` to export FBX files from GameObjects that have animation clips attached to them.
Follow the instructions [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Repurposing-Replacing-an-animation#5-unity-attach-animation-to-another-engage-body-model-with-skeletonrigging).

Be aware that this will not include `Animation Event` data, since those are a Unity concept, and not part of FBX files. You will need to add the events back later when reimporting into Engage.

### Exporting animations with AssetStudio
This is unrelated to the `AssetRipper` method above. 

Another way to export animations is with AssetStudio. Despite what the menu option says, this does not actually export animation clips, as FBXs do not include `Animation Event` data. `Animation Events` are a Unity concept, and not part of FBX files. You will need to rip the Animation Clips using `AssetRipper` if you intend to re-import the animations into Engage, 

Steps to export animations with AssetStudio (adapted from `zer0ducks` guide):
1. Create a new temporary folder.
2. Drag in the `.bundle` files of the animations you want to export.
3. Drag in a `.bundle` file of a `uBody` model. It should match the gender of the animation you want to export.
4. Open the temporary folder with AssetStudioGUI by clicking File → Load Folder
5. In Scene Hierarchy, check all the files. 
<img width="450" alt="image" src="https://github.com/user-attachments/assets/ff815b29-9298-46d8-93b6-8bcf27ab753b" />

6. Select all the animations under `Asset List`
<img width="426" alt="image" src="https://github.com/user-attachments/assets/6a260089-37d4-4a23-bf8e-7280ee842891" />

7. Model → Export selected objects (merge) + Selected animations clips
<img width="498" alt="image" src="https://github.com/user-attachments/assets/c03e6770-dd17-4a65-a96a-8e62580e8da6" />

### Importing Engage Animations into Unity
Once you have your FBX and desired animation clips exported, here are some tips on handling them in Blender. This is not a Blender tutorial. 

1. You can import FBX files into Blender with this import option here: 

<img width="498" alt="image" src="https://github.com/user-attachments/assets/22dbb4e2-591d-4c2b-a5e8-232d9d26fa92" />

2. Do not import them with any special tools that will "fix" the bone orientations. They must be kept the way that the game has them.

3. When the file is imported into Blender, you will probably see nothing.

<img width="966" alt="image" src="https://github.com/user-attachments/assets/200563c2-4035-4479-a326-3ffbd8337fc6" />

You can scale it up by 100x to see it better. Remember to lower the scale afterwards.



