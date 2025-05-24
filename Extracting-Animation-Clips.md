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

### Ripping the animations
1. Have AssetRipper open that folder.
2. Then, Export -> Export All Files.
3. Make a new destination folder and then provide its path to AssetRipper.
4. Choose the `Export Unity Project` option
5. Once the export finishes, your animations and their dependencies will be in the Asset/Share folder of the exported project.
6. You can then move those animations along with their dependencies, into your Engage unity project. Do this with your file explorer, and make sure you include the assets along with their meta files. The meta files are required to make sure the dependencies resolve correctly.

Now you should be able to see your animations in Unity.

### Building your animations for Engage
1. Set the addressables for all the dependencies and your animation
2. Build with the Divine Dragon Builder.
3. Remember to delete any dependencies that you don't actually want to patch. 

### Exporting animation clips as an FBX file
You can use the Unity package `FBX Exporter` to export GameObjects that have animations attached to them.
Follow the instructions [here](https://github.com/DivineDragonFanClub/Lythos/wiki/Repurposing-Replacing-an-animation#5-unity-attach-animation-to-another-engage-body-model-with-skeletonrigging).


